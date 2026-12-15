# Number theory: definitions 101 to 200 of 2013

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Kottwitz invariant

The Kottwitz invariant is the map κ_G:B(G)→π_1(G)_Γ induced by the Kottwitz homomorphism G(L)→π_1(G)_I and passage to Frobenius coinvariants. It is functorial in G and normalized for GL_n by the valuation of the determinant; I is inertia and Γ is the full absolute Galois group.

Built on: Kottwitz set; Algebraic fundamental group of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [BunGAndNewtonStrata §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (same); [ReductiveGroupsPartII §RG2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Status of the work: defined in BunGAndNewtonStrata §1.8.  
Needed by 10 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Kottwitz invariant (κ:B(G)→π_1(G)_Γ, with κ_GL_n=v_p det)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Kottwitz invariant (general connected reductive G over a local field E)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Kottwitz character (character-valued basic invariant lambda_b; rigid analogue lambda_z supplied by gerbe duality)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Kottwitz invariant (reductive G, determinant-valuation normalization)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Kottwitz invariant (B(G) to pi_1(G)_Gamma, valuation normalization)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Kottwitz homomorphism (prequotient homomorphism G(Fbreve) to pi_1(G)_I)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Kottwitz invariant (Néron-model and z-extension construction; determinant-valuation normalization)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Kottwitz homomorphism (full homomorphism G(L)→π_1(G)_I before Frobenius coinvariants)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Kottwitz homomorphism (the homomorphism κ_G:G(F̆)→π₁(G)_I itself, and its Frobenius-fixed version on G(F))
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Kottwitz invariant (κ_G on B(G) via Néron models of tori and z-extensions)

### Local L-factor

Also: Local standard L-factor.  
For a Weil–Deligne parameter (ρ,N), the local L-factor is det(1−q⁻ˢρ(Frob_geom) on (ker N)^I)⁻¹, and at infinity it is the corresponding product of shifted gamma functions. Representation-theoretic constructions specify the same normalized factor by zeta integrals or Langlands data where comparison is known.

Built on: Archimedean L-factor; Langlands quotient; Local Langlands parameter.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ArithmeticGaloisRepresentations §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.2.1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.1.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Status of the work: defined in ArithmeticGaloisRepresentations §2.5.  
Needed by 10 papers (checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Local L-factor (classical-group × GL_k factors including nongeneric Langlands data)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Local L-factor (finite and archimedean factors with Gamma_R and Gamma_C normalization)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Local L-factor (geometric Frobenius and archimedean Gamma factors)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Artin local factor (Artin determinant factor with associated epsilon and gamma conventions)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Local L-factor (geometric Frobenius, standard dual representations and archimedean factors)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Local L-factor (geometric Frobenius and paper-specific Tate-twist normalization)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Local standard L-factor (GL_n standard factor as normalized generator of Godement–Jacquet integral ideal)
- [Hiraku Atobe, Satoshi Kondo, Seidai Yasuda, *Local newforms for the general linear groups over a non-archimedean local field*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Local standard L-factor (standard GL_n local factors)
- [Matthew Emerton, Robert Pollack, Tom Weston, *EXPLICIT RECIPROCITY LAWS AND IWASAWA THEORY FOR MODULAR FORMS*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0073): as Local Euler factor of a newform at p (Euler factor of a newform at p, (1−a_p p^{−s}+ψ(p)p^{k−1−2s})^{−1} with ψ(p)=0 if p|N; the paper's no-pole hypothesis at s=j+1)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Weil–Deligne local L-factor (det(1−p^{-s}r(Frob)|(ker M)^I)^{-1} for the tensor of the parameters of π_p and its contragredient)

### Modification of a principal bundle

Also: Modification of a G-bundle.  
On an algebraic curve X, a modification of E along an effective Cartier divisor D is a bundle E′ with an isomorphism E′|_(X−D) → E|_(X−D). On an analytic curve require this isomorphism and its inverse to be meromorphic along D, equivalently locally of bounded pole order in every associated vector bundle. Fix the direction of the isomorphism when specifying relative position.

Built on: Principal G-bundle; de Rham affine Grassmannian.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RelativeFarguesFontaine §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower); [RelativeFarguesFontaine §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.16.  
Needed by 10 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Modification of a G-bundle (modification of the trivial G-bundle at the untilt point on the Fargues–Fontaine curve)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Elementary modification (GL_n-bundles with lower and upper length-one modifications at specified legs)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Vector bundle modification (GL_n modification along the untilt divisor using a B_dR^+ lattice)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Modification (modifications and ordered chains along graphs of legs)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Meromorphic modification (meromorphic vector-bundle and G-torsor modifications along Cartier divisors)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Elementary modification (elementary positive or negative vector-bundle modifications along a leg graph)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Modification of a vector bundle (GL_n vector-bundle modifications along moving leg graphs, signed elementary quotients, preserving Iwahori flags even at collisions)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Elementary modification (lower/upper elementary (length-one) modifications of vector bundles at a leg graph; paired unitary Hecke steps)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Modification of bundles on the Fargues-Fontaine curve (G-bundles on X_S modified along relative Cartier divisors)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Modification of a principal bundle (Beauville–Laszlo modification E_(b,x) of E_b at the untilt divisor ∞)

### Perfect complex

Over a ring A, a perfect complex is an object of D(A) represented by a bounded complex of finitely generated projective modules; on a scheme it is locally quasi-isomorphic to a bounded complex of finite-rank locally free sheaves. For any unital ring these are the compact objects of D(A), and for a commutative ring they are also exactly the dualizable objects for the derived tensor product.

Built on: Derived category.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DerivedModuleAlgebra §1.E.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra); [EnhancedDerivedSheaves §E1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [EnhancedDerivedSheaves §E1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves); [VirtualFundamentalClass §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (narrower).  
Status of the work: defined in DerivedModuleAlgebra §1.E.0.  
Needed by 10 papers (checked and corrected):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Perfect complex (rings and schemes)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Perfect complex (complexes over nonnoetherian A_inf)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Perfect complex (rings, schemes and quotient stacks)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Perfect complex (ringed-site objects with perfect evaluations and specified derived base change)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Perfect complex (perfect sheaf complexes on formal schemes, acyclic off a prescribed closed support)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Perfect complex (Breuil–Kisin coefficient ring)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Perfect complex (stalkwise perfect complexes over Λ[C_p]; bounded-flat variant only for the larger ind-constructible Tate quotient)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Perfect complex (bounded finite free representatives over the coefficient local ring)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Perfect complex (Locally bounded finite locally free complexes on formal schemes, with homology supported on a specified closed subset)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Perfect complex (general)

### Toroidal compactification

A toroidal compactification is a compactification obtained by replacing torus torsors in boundary degeneration charts with torus embeddings attached to compatible rational polyhedral fans. For Shimura varieties the fans must satisfy arithmetic invariance and cusp compatibility, and smoothness or projectivity depends on the corresponding properties of the chosen decompositions.

Built on: PEL Shimura variety; Rational polyhedral fan; Semiabelian scheme; Torus embedding.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ShimuraCompactifications §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [ShimuraCompactifications §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [ShimuraCompactifications §8.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower).  
Status of the work: defined in ShimuraCompactifications §2.3.  
Needed by 10 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Toroidal compactification (PEL Shimura varieties with cusp-compatible fans)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Toroidal compactification (Siegel varieties and compatible Igusa towers)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Toroidal compactification (Compatible toroidal fans in a Hodge-type Shimura tower)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Toroidal compactification (Smooth genus-two compactification with canonical/subcanonical bundles)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Toroidal compactification (smooth admissible PEL cone decomposition)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Toroidal compactification (smooth projective Hilbert modular compactification)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Toroidal compactification (integral Siegel variety with compatible cusp fans and semiabelian extension)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Toroidal compactification (smooth projective toroidal compactification of a Shimura variety with normal crossings boundary; deeper p-levels by normalization)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Toroidal compactification (Pink's toroidal compactifications Sh^tor_{K,E}, smooth projective at bottom level, normalized at deeper p-levels (finite Kummer étale transitions))
- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Toroidal compactification (Siegel modular varieties and universal abelian varieties, B(Γ)_Π→A(Γ)_Σ)

### Weil height for a line bundle

For projective coordinates over a finite extension, a logarithmic Weil height is the weighted sum of log max_i|x_i|_v normalized by the ground-field degree convention and the product formula. A line-bundle height is obtained from embeddings for ample powers and extended additively to general line bundles, well defined up to a bounded function.

Built on: Rational line bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HeightsRationalPointsAndObstructions §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider).  
Status of the work: planned for HeightsRationalPointsAndObstructions, after §0.16.  
Needed by 10 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Weil height for a line bundle (projective varieties over number or function fields)
- [Tim Browning, Pierre Le Boudec, Will Sawin, *The Hasse principle for random Fano hypersurfaces*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p03): as Anticanonical height (Euclidean anticanonical height h_2^(n+1−d) on degree-d projective hypersurfaces, including singular members)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Weil height (absolute logarithmic height on algebraic points, modulo bounded functions)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Function-field Weil height (one-variable function field over algebraically closed constants; division by extension degree); Weil height associated to a line bundle (number-field and one-variable function-field height machine); Moriwaki height (Moriwaki height over an arithmetically polarized finitely generated field)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Weil height of a line bundle (height class modulo bounded functions)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Naive height (geometric function-field model height by intersection, divided by residue-field degree)
- [Junyi Xie, Xinyi Yuan, *Partial heights, entire curves, and the geometric Bombieri-Lang conjecture*, Acta Mathematica 236 (2026), no. 2](https://doi.org/10.4310/acta.2026.v236.n2.n2): as Weil height (geometric function field k(B): h(x)=deg(x^*𝓛) on K-points from a projective model and extension, modulo bounded functions)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Logarithmic Weil height (absolute logarithmic Weil height h∘ι on a quasi-projective variety over a number field via a locally closed immersion into projective space; defined up to bounded functions)
- [Christopher Daw, Martin Orr, *Zilber–Pink in a product of modular curves assuming multiplicative degeneration*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0011): as Logarithmic Weil height (absolute logarithmic height on A^n(Q̄): h of (1:s_1:…:s_n))
- [Niki Myrto Mavraki, Harry Schmidt, *On the dynamical Bogomolov conjecture for families of split rational maps*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0041): as Weil height associated to a line bundle (height machine h_N for an ample line bundle N on B(Q̄), up to bounded functions); Geometric point height (geometric (function-field) height: h_K(x)=[F:K]^{−1}Σ_{v∈B_F} max_i{−ord_v(x_i)}, equivalently normalized degree of x^*O(1); summed on products)

### Weil pairing

For an abelian scheme A and an integer n invertible on the base, the Weil pairing is the canonical perfect bilinear pairing A[n]×A^∨[n]→μ_n furnished by Cartier duality, equivalently by the Poincaré line bundle. Composing with a polarization of degree prime to n identifies the two torsion factors and gives a perfect alternating pairing on A[n], in particular for any principal polarization.

Built on: Abelian scheme; Cartier dual; Poincaré line bundle; Polarization of an abelian scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AbelianSchemesAndArithmeticModuli §A3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (wider); [AbelianSchemesAndArithmeticModuli §A3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [AbelianSchemesAndArithmeticModuli §A4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Status of the work: defined in AbelianSchemesAndArithmeticModuli §A3.5.  
Needed by 10 papers (checked):

- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Weil pairing (level-ℓ symplectic pairing of a principally polarized abelian scheme)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Weil pairing (finite torsion and induced Tate-module polarization pairings)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Weil pairing (polarization pairing on finite torsion and rational Tate modules)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Weil pairing (torsion pairing for symplectic PEL levels and isotropic subgroup flags)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Weil pairing (prime-to-characteristic torsion, polarized pairing and cyclotomic Galois action)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Weil pairing (Prime-to-n polarized torsion and Galois-equivariant alternating pairing)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Weil pairing (prime-to-p finite torsion and Tate limits)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Weil pairing (polarized prime-to-p Tate pairing and orthogonal complements)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Weil pairing (principal-polarized finite torsion and p-adic Tate pairing)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Weil pairing (A[n]×A^∨[n]→μ_n, composed with a polarization; compatible system giving the Tate-module pairing)

### Étale fundamental group

For a connected scheme X with geometric point x, its étale fundamental group is the automorphism group of the fiber functor at x on finite étale covers of X. It carries the profinite topology from its finite quotient actions, and changing the basepoint gives an isomorphism defined up to inner conjugacy.

Built on: Étale site.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleCohomologyFoundations §F.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [AdicEtaleGeometry §A1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower); [InverseGaloisAndArithmeticFundamentalGroups §IG.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/InverseGaloisAndArithmeticFundamentalGroups) (narrower).  
Status of the work: planned for DiamondEtaleCohomology.  
Needed by 10 papers (checked):

- [Anna Cadoret, Chun-Yin Hui, Akio Tamagawa, *Geometric monodromy — semisimplicity and maximality*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p05): as Étale fundamental group (geometric and arithmetic groups of a smooth variety over a finite field)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Étale fundamental group (connected scheme with geometric base point)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Etale fundamental group (geometric basepoint and inner ambiguity)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Étale fundamental group (general)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Étale fundamental group (general)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Étale fundamental group (connected schemes with geometric base point)
- [Melanie Matchett Wood (appendix with Philip Matchett Wood), *Nonabelian Cohen–Lenstra moments*, Duke Mathematical Journal (2019)](https://people.math.harvard.edu/~mmwood/Publications/): as Geometric tame fundamental group (geometric prime-to-p quotient for P^1 minus finitely many points in characteristic p)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Étale fundamental group (connected analytic space and geometric base point)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Étale fundamental group (diamonds and Frobenius-descent quotients in Drinfeld's lemma)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Étale fundamental group (connected schemes with geometric base point)

### σ-centralizer

Also: Sigma-centralizer; Frobenius centralizer.  
For b∈G(L), the σ-centralizer J_b is the group functor on E-algebras R given by {g∈G(R⊗_E L):g b=b σ(g)}, with σ acting on the L factor. It is the automorphism group of the associated G-isocrystal and, for the standard reductive setting, is represented by an algebraic group over E.

Built on: Kottwitz set; Isocrystal with G-structure.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [BunGAndNewtonStrata §1.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata); [AdmissiblePairsAndPadicHodgeStructures §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower).  
Status of the work: defined in BunGAndNewtonStrata §1.13.  
Needed by 10 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as σ-centralizer (Q_p-group J_b and PEL self-quasi-isogenies)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Automorphism group of a G-isocrystal (tensor automorphism E-group of a G-isocrystal)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Sigma-centralizer group (basic class; inner form of G)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Isocrystal automorphism group (tensor automorphisms of a possibly nonreductive G-isocrystal)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Group of self-quasi-isogenies (σ(g)b=bg; equals J_(b⁻¹) in the standard bσ convention)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Sigma-centralizer (automorphism group of a bσ G-isocrystal)
- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Sigma-centralizer (reductive F-group of Frobenius-twisted automorphisms)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Sigma-centralizer (general)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as sigma-centralizer group G_b (G_b for b∈G(Ĕ); its E-points G_b(E))
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Basic inner twist (basic b: the inner form G_b=J_b and the induced map B(G)→B(G_b))

### Abstract root datum of a reductive group

Also: Abstract Cartan root datum.  
For a connected reductive group G over k, choose a maximal torus T in G over a separable closure and take its geometric character and cocharacter lattices, roots, coroots and perfect pairing. Conjugation identifies these data for different tori only up to the Weyl group. Choosing a geometric Borel containing T gives a based datum whose isomorphism class has the canonical base-preserving Galois action, obtained by transporting each conjugate Borel-torus pair back to the chosen pair.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ReductiveGroups §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower); [ReductiveGroupsPartII §RG2.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [QuantumGroupsAtRootsOfUnity §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumGroupsAtRootsOfUnity) (narrower); [QuantumEnvelopingAlgebras §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/QuantumEnvelopingAlgebras) (narrower).  
Status of the work: planned for ReductiveGroups, after §7.3.  
Needed by 9 papers (checked and corrected):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Abstract Cartan root datum (complex group with real structure)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Root datum (general)
- [Philippe Gille, Raman Parimala, *A local-global principle for twisted flag varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Absolute root system (absolute root system obtained by forgetting character lattices and coroot data)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Root datum (based reduced crystallographic root datum for dominance)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Root datum (based root datum and its Galois action)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Root datum of a reductive group (based root datum with pinned Galois descent)
- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Root datum (based root data and fixed root numbering)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Root datum of a reductive group (based geometric root datum with Galois descent action)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Root datum (absolute datum of the quasi-split inner form, with relative roots for A and positivity from B)

### Artin conductor

For a finite-inertia representation V in characteristic different from the residue characteristic, the local Artin conductor exponent is a(V)=sum_(i≥0)(|G_i|/|G_0|) codim V^(G_i), using lower ramification groups in a finite extension through which inertia acts; the terms with i≥1 form the Swan conductor. For a Weil–Deligne pair (r,N) set a(r,N)=a(r)+dim V^I−dim(ker N)^I, and the global conductor is the product of prime ideals raised to these local exponents. For a one-dimensional local character the exponent is the least n≥0 for which the character is trivial on U^n, where U^0=O_K^× and U^n=1+m_K^n for n≥1; the conductor ideal is m_K^n.

Built on: Weil–Deligne representation; Local Weil group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ArithmeticGaloisRepresentations §3.2 The Artin conductor and its integrality](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations); [ArithmeticGaloisRepresentations §3.3 Weil–Deligne and global conductors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations); [AutomorphicLFunctionsAndLocalFactors §AL.3.10.4 Ramified rank-one curve reciprocity](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Status of the work: defined in ArithmeticGaloisRepresentations §3.2.  
Needed by 9 papers (checked):

- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Artin conductor (Abelian-surface Weil–Deligne conductor, including monodromy correction)
- [Ashay A. Burungale, Shinichi Kobayashi, Kazuto Ota, *Rubin's conjecture on local units in the anticyclotomic tower at inert primes*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p08): as Conductor of a character (Finite-order Lubin–Tate characters; nontrivial level n has conductor p^(n+1))
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Artin conductor (Prime-to-p conductor of a residual representation)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Conductor (Weil–Deligne conductor including monodromy and its global ideal)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Artin conductor (prime-to-p residual Artin conductor)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Artin conductor (prime-to-p residual conductor)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Artin conductor (quasi-unipotent ℓ-adic symmetric powers, codimension plus Swan)
- [Fu-Tsun Wei, *Algebraic relations among special gamma values and the Chowla–Selberg phenomenon over function fields*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-3): as Character conductor (rank-one finite conductor over F_q[t]; omit infinity and the unramified constant-field factor)
- [Hiraku Atobe, Masao Oi, Seidai Yasuda, *Local newforms for generic representations of unramified odd unitary groups and the Fundamental Lemma*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0057): as Artin conductor (Weil representations with finite inertia image); Weil–Deligne conductor (conductor c(φ)=a(r)+dim V^I−dim (ker N)^I of a Weil–Deligne representation)

### Bloch–Kato Selmer group

Also: Bloch–Kato global Selmer group.  
For a p-adic representation V of the Galois group of a number field K, H¹_f(K,V) is the kernel of H¹(K,V)→∏_v H¹(K_v,V)/H¹_f(K_v,V). The local conditions are Bloch–Kato’s finite conditions, with zero condition at archimedean places.

Built on: Bloch–Kato finite local condition.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SelmerIwasawaCohomology §2.9 Compact and rational Galois Selmer groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (wider); [SelmerIwasawaCohomology §4.9 The Bloch–Kato local condition on `T` and `W`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower); [SelmerIwasawaCohomology §4.24 Global finite Selmer reductions and conjugation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SelmerIwasawaCohomology) (narrower).  
Status of the work: defined in SelmerIwasawaCohomology §2.9.  
Needed by 9 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Bloch–Kato global Selmer group (p-adic representation attached to a weight-two newform)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Bloch–Kato Selmer group (global finite Selmer conditions with crystalline conditions at p and coefficient extension)
- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Crystalline Selmer group (integral relaxed Selmer group: crystalline at p and unrestricted at other places in S)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Bloch–Kato Selmer group (crystalline at p, unramified outside T, with relaxed conditions at other primes in T)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Bloch–Kato Selmer group (Rational central-critical representation of a CM newform)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Bloch–Kato Selmer group (Torsion quotient V/T for the rank-ten adjoint symplectic representation)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Bloch–Kato Selmer group (ordinary nonexceptional representations over a CM field)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Bloch–Kato Selmer group (E_λ-valued Rankin–Selberg representations)
- [Matthew Emerton, Robert Pollack, Tom Weston, *EXPLICIT RECIPROCITY LAWS AND IWASAWA THEORY FOR MODULAR FORMS*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0073): as Bloch-Kato Selmer group (discrete module A*_f(−j) over K_n, strict unramified conditions away from p and H^1_f at p; G_n-module structure)

### Complete intersection subscheme

Also: Scheme-theoretic complete intersection; Complete intersection of divisors; Complete intersection of ample divisors.  
A closed subscheme Y⊂X is a local complete intersection if its ideal is locally generated by a regular sequence. It is a global complete intersection of codimension c in the line-bundle sense if it is cut out scheme-theoretically by c sections of line bundles forming a regular sequence locally; expected codimension in a smooth ambient space gives the usual criterion.

Built on: Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [PurityForFlatCohomology §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (narrower); [SchemeKTheoryOperationsPartII §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeKTheoryOperationsPartII) (narrower); [SchemeAndStackFoundations §2.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [SchemeAndStackFoundations §0.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §5.5.  
Needed by 9 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Scheme-theoretic complete intersection (global line-bundle sections in a smooth projective toric variety)
- [Tim Browning, Pierre Le Boudec, Will Sawin, *The Hasse principle for random Fano hypersurfaces*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p03): as Projective hypersurface (one nonzero homogeneous equation in projective space, with scheme multiplicities)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Local complete intersection morphism (local complete intersection morphism via regular immersion followed by smooth map)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Regular embedding (regular closed immersion of schemes or stacks, including smooth diagonals)
- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Projective hypersurface (one homogeneous equation in projective space; fiberwise nonzero section of O(d))
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Local complete intersection morphism (lci morphism locally factored through a smooth ambient scheme); Regular immersion (regular closed immersion, locally generated by a regular sequence)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Regular immersion (regular closed or locally closed immersions of DM stacks)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Regular closed immersion (regular closed immersion of schemes or stacks of constant codimension d)
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Complete intersection of ample divisors (smooth complete intersections of g−d ample divisors in a g-dimensional abelian variety)

### Completed maximal unramified extension

Also: Completion of the maximal unramified extension.  
For a complete discretely valued field E, choose a separable closure and complete its maximal unramified subextension in the extended valuation. For a local field with residue field F_q, this completed field carries the continuous automorphism sigma lifting q-power residue Frobenius, fixing E and its chosen uniformizer.

Built on: Maximal unramified extension.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [RamificationOfCompleteDiscretelyValuedFields §4a.3 Completed maximal unramified base change](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RamificationOfCompleteDiscretelyValuedFields) (narrower); [ReductiveGroupsPartII §RG2.0.4 the completed maximal unramified extension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: planned for RamificationOfCompleteDiscretelyValuedFields, after §4a.3.  
Needed by 9 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Completed maximal unramified extension (Ebreve with its q-Frobenius for E-isocrystals)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Completed maximal unramified extension (p-adic field, with arithmetic q-power Frobenius)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Completed maximal unramified extension (Q_p-breve with arithmetic residue Frobenius)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Completed maximal unramified extension (completion of E^nr with algebraically closed residue field)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Completed maximal unramified extension (general)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Completed unramified coefficient ring (Integral coefficient ring O_hat(Q_p^nr)=W(F_pbar))
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Completed maximal unramified extension (Ĕ for a nonarchimedean local field E with q-Frobenius σ)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Completed maximal unramified extension (p-adic local field F, breve F)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Completion of the maximal unramified extension (breve F for a p-adic local field F, with O_{breve F} and residue field k=F_p-bar)

### de Rham affine Grassmannian

For a reductive p-adic group G, its B_dR+ affine Grassmannian is the sheaf of G-torsors on the B_dR+ formal disk equipped with a trivialization after inverting its distinguished parameter. On algebraically closed complete field points it is G(B_dR)/G(B_dR+); relative position gives Schubert strata indexed by cocharacters, and the minuscule stratum identifies with the corresponding flag variety.

Built on: de Rham period ring; Principal G-bundle; Isotropic flag variety.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdmissiblePairsAndPadicHodgeStructures §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (wider); [GeometricSatakeAndFusion §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (wider); [EndoscopicTransferAndUnitaryTraceComparison §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [GeometricSatakeAndFusion §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Status of the work: defined in AdmissiblePairsAndPadicHodgeStructures §5.1.  
Needed by 9 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as de Rham affine Grassmannian (G(B_dR)/G(B_dR+) and minuscule Schubert cells)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Beilinson–Drinfeld Grassmannian (multileg relative Beilinson–Drinfeld Grassmannian and its local Hecke double quotient)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as de Rham affine Grassmannian (mu-bounded Schubert locus and b-twisted target)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as de Rham affine Grassmannian (connected, possibly nonreductive G; exact Schubert cell)
- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Affine Grassmannian (equal-characteristic fpqc LG/L+G; also Witt and de Rham variants)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Affine Grassmannian (equal-characteristic fpqc LG/L+G; also Witt and de Rham variants)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as B_dR+ affine Grassmannian (relative B_dR+ torsors for reductive G over an algebraically closed complete C)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as B⁺_dR-affine Grassmannian (reductive G over F; v-sheaf quotient LG/L⁺G over an untilt)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as B_dR^+-Grassmannian (over Spd F on affinoid perfectoid F-algebras)

### Diamond

A diamond is a sheaf of sets on characteristic-p perfectoid spaces for the v-topology admitting a presentation X/R, where X is perfectoid and R is a pro-étale equivalence relation represented by perfectoid spaces. The quotient is a sheaf quotient, so its values are not in general the pointwise orbit sets.

Built on: Perfectoid space; v-topology; Pro-étale site.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DiamondsAndVStacks §D4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same); [DiamondsAndVStacks §D5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Status of the work: defined in DiamondsAndVStacks §D4.1.  
Needed by 9 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Diamond (diamonds over characteristic-p perfectoid spaces)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Diamond (including locally spatial diamonds and Spd F)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Diamond (spatial and locally spatial variants)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Diamond (diamonds and integral untilt base v-sheaves)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Diamond (pro-étale quotient presentation on characteristic-p perfectoid spaces)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Diamond (general, including spatial and locally spatial diamonds)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Diamond (v-sheaves, diamonds, spatial and locally spatial diamonds)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Diamond (including locally spatial diamonds)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Diamond (diamonds, spatial and locally spatial diamonds)

### Galois representation attached to a cuspidal eigenform

For a normalized cuspidal Hecke eigenform f of weight k and nebentypus χ, the attached semisimple p-adic representation in the arithmetic-Frobenius convention is characterized at good primes ℓ by det(X−ρ_f(Frob_ℓ^arith))=X²−a_ℓX+χ(ℓ)ℓ^{k−1}. The cohomological convention is its dual, whose geometric-Frobenius polynomial has that same displayed form; coefficient embeddings and Tate twists must be specified.

Built on: Frobenius element; Modular abelian variety attached to a newform; Tate-module Galois representation; Unramified Galois representation.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [AutomorphicGaloisRepresentations §1.5 Rank-two newform realisation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentations) (narrower); [AlgebraicModularFormsAndSerreWeights §6.4 The Artin representation of a classical weight-one form](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModularFormsAndSerreWeights) (narrower); [AutomorphicGaloisRepresentations §1.7 Higher-weight classical existence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicGaloisRepresentations) (narrower).  
Status of the work: defined in AutomorphicGaloisRepresentations §1.5.  
Needed by 9 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Galois representation attached to a weight-two newform (covariant Tate module of a weight-two modular abelian variety)
- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Galois representation associated to an eigenform (geometric-Frobenius cohomological convention)
- [Christophe Breuil, Brian Conrad, Fred Diamond and Richard Taylor, *On the modularity of elliptic curves over Q: wild 3-adic exercises*, Journal of the American Mathematical Society 14 (2001), 843–939](https://www.ams.org/journals/jams/2001-14-04/S0894-0347-01-00370-8/): as Galois representation attached to an eigenform (Cuspidal eigenforms of weight at least one; arithmetic Frobenius)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Galois representation attached to a newform (Kato cohomological realization, with its dual and central Tate-twist convention)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Newform Galois representation (newform representation with arithmetic Frobenius trace a_q)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Galois representation attached to a newform (newforms, including finite-image weight-one representation)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Galois representation attached to a newform (newform Galois representation, including weight one)
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Galois representation of a newform (geometric-Frobenius cohomological realization of a newform)
- [Matthew Emerton, Robert Pollack, Tom Weston, *EXPLICIT RECIPROCITY LAWS AND IWASAWA THEORY FOR MODULAR FORMS*, Duke Mathematical Journal 174 (2025), no. 11](https://doi.org/10.1215/00127094-2024-0073): as Galois representation attached to a newform (newform of weight k and nebentypus ψ, cohomological (geometric-Frobenius) normalization, det ρ_f=ψ^{-1}ε^{1−k})

### Invariant differential

Also: Hodge bundle.  
For a group scheme G→S with identity e, the module of invariant differentials is ω_G=e^*Ω¹_(G/S). When G is smooth it is locally free, identifies with translation-invariant relative one-forms and is dual to Lie(G/S); for an abelian scheme it is the Hodge bundle, whose determinant is a separate line bundle.

Built on: Kähler differential; Lie algebra of a group scheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AbelianSchemesAndArithmeticModuli §A1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [ShimuraCompactifications §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [HodgeTateAndCanonicalSubgroups §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [JetSchemesAndArcSpaces §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (same).  
Status of the work: defined in JetSchemesAndArcSpaces §5.2.  
Needed by 9 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Invariant differential (Hodge bundle of a CM abelian scheme)
- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Invariant differential (elliptic Hodge line)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Hodge bundle (abelian and semiabelian Hodge bundles)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Invariant differential (cotangent bundle at zero of an abelian scheme, decomposed by O_B-action)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Hodge bundle (Rank-one Hodge bundle of a universal generalized elliptic curve)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Hodge bundle (Rank-two Hodge bundle and semiabelian boundary extension)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Invariant differential (cotangent bundle at the identity of an abelian scheme; top exterior power gives its Hodge line)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Hodge bundle (rank-two Hodge bundle of the universal semiabelian scheme)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Invariant differential (identity cotangent bundle and its dual Lie bundle)

### Iwahori subgroup

Also: Pro-p Iwahori subgroup; Iwahori subgroup of a p-adic group; Opposite Iwahori subgroup I⁻.  
An Iwahori subgroup of a reductive group over a nonarchimedean local field is the parahoric subgroup associated to an alcove; for a split integral model it is the inverse image of a Borel subgroup of the residue group. Its pro-p radical is the pro-p Iwahori subgroup, the inverse image of the Borel’s unipotent radical in this model.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same); [ReductiveGroupsPartII §Iwahori and congruence levels of classical groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.0.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower); [PotentialAutomorphyInfrastructure §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructure) (narrower).  
Status of the work: defined in ReductiveGroupsPartII §RG2.3.3.  
Needed by 9 papers (checked):

- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Iwahori subgroup (GL₂(O_K) inverse images of B(k) and its unipotent radical)
- [Akshay Venkatesh, *Derived Hecke algebra and cohomology of arithmetic groups*, Forum of Mathematics, Pi (2019)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/BADF0B03E07822811271129A9C7BEDED): as Iwahori level structure (Iwahori, pro-unipotent level and finite torus deck quotients)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Iwahori subgroup (equal-characteristic Iwahori and its first affine-root filtration steps)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Iwahori subgroup (GL_n Iwahori and deeper Iw(b,c) upper-triangular/unipotent congruence subgroups)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Iwahori subgroup (inverse image of the Borel in the split residue group)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Iwahori subgroup (PGL_n Iwahori and pro-unipotent reduction subgroup)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Iwahori subgroup (GSp4 standard Iwahori and periodic lattice chain)
- [Kojiro Matsumoto, *On the potential automorphy and the local-global compatibility for the monodromy operators at p≠l over CM fields*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0079): as Iwahori subgroup (GL_n(O_{F_v}) Iwahori and Iw_v(b,c): upper triangular mod ϖ^c, unipotent mod ϖ^b)
- [Valentin Buciumas, Manish M. Patnaik, *Metaplectic covers of p-adic groups and quantum groups at roots of unity*, Duke Mathematical Journal 174 (2025), no. 16](https://doi.org/10.1215/00127094-2025-0022): as Iwahori subgroup (opposite Iwahori I⁻ in split G(O), viewed in the metaplectic cover through the K-splitting)

### Kottwitz determinant condition

Also: PEL determinant condition.  
For an action of an order O in a semisimple algebra on an abelian scheme or p-divisible group, the Kottwitz determinant condition requires the characteristic polynomial of each a in O on the Lie bundle to equal the polynomial prescribed by the reference PEL Hodge module. For a CM field with multiplicities r_tau it is det(T-iota(a)|Lie)=product_tau (T-tau(a))^(r_tau), interpreted over the reflex base and then pulled back to the test scheme.

Built on: PEL datum; Lie algebra of a group scheme; Reflex field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PELModuli §M0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (same); [PELModuliPartII §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Status of the work: defined in PELModuli §M0.18.  
Needed by 9 papers (checked):

- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Kottwitz determinant condition (PEL O_F-action with prescribed signature multiplicities)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Kottwitz determinant condition (unitary O_F action with signature (1,n−1) locally and specified global multiplicities)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Determinant condition (PEL determinant law on Lie(A) with prescribed embedding multiplicities)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Kottwitz determinant condition (endomorphism characteristic polynomials on Lie(A))
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Kottwitz determinant condition (O_K action of unitary signature (n,1))
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Signature of an imaginary quadratic action (imaginary-quadratic Lie signature (r,1), relative to a chosen embedding)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Kottwitz determinant condition (O_F-linear p-divisible groups with Lie signatures (n-1,1), (1,0) and (0,1))
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Kottwitz determinant condition (signature (1,n−1) locally, char. polynomial (T−a)(T−ā)^{n−1}; global multiplicities from a CM type with distinguished φ0)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Kottwitz signature condition (imaginary quadratic O_F, signature (n−r,r): char. poly (T−a)^{n−r}(T−a^σ)^r on Lie A or Lie X)

### Loop group

Also: Positive loop group; Formal loop group; Loop group G((z)); Arc group G[[z]]; Iwahori subgroup.  
For a group scheme G on a relative curve and a relative effective divisor D, the positive loop group is the sheaf of sections of G on the formal completion along D, and the loop group is the sheaf of sections on its punctured formal completion. In a trivial formal disk these are R to G(R[[t]]) and R to G(R((t))); analytic de Rham loops instead use the completed period rings at untilt divisors.

Built on: Formal completion; Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GeometricSatakeAndFusion §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [FormalConnectionsOpers §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower); [ElementarySubgroupsOfChevalleyGroups §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ElementarySubgroupsOfChevalleyGroups) (narrower); [ReductiveGroupsPartII §RG2.3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower).  
Status of the work: planned for GeometricSatakeAndFusion, after §0.31.  
Needed by 9 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Loop group (relative v-sheaf groups LG and L+G at finitely many divisors on the Fargues–Fontaine curve)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Loop group (GL_n loops in v+p for the Iwahori group scheme model; positive loops impose triangularity modulo v)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Loop group (algebraic formal loops and positive loops)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Loop group (Laurent-series loop functor); Positive loop group (power-series positive loop functor)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Mixed-characteristic loop group (Witt-vector loops, positive parahoric loops and length-m Witt truncations)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Witt vector loop group (Witt-vector loop groups LG(R)=G(W_O(R)[1/π]), L⁺𝒢(R)=𝒢(W_O(R)) and congruence subgroups L^{>n}𝒢 on perfect k-algebras)
- [Syu Kato, *Loop structure on equivariant $K$-theory of semi-infinite flag manifolds*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.2): as Loop group and Iwahori subgroup (G simple simply connected over C, with I, I^− and loop rotation)
- [Pablo Boixeda Alvarez, Ivan Losev, *Affine Springer fibers, Procesi bundles, and Cherednik algebras*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0027): as Loop group (loop group G((t)) and arc group G[[t]] of a complex reductive group as ind-/group-scheme functors, with loop Lie algebra g⊗C((t))); Iwahori subgroup (Iwahori subgroup I ⊂ G[[t]] (preimage of B under t=0) and its Lie algebra)
- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Arc group (arc group G_O = G(C[[t]]) of a complex reductive group, as inverse limit of jet groups); Loop group (loop group ind-scheme G_K = G(C((t))) of a complex reductive group)

### Moduli stack of principal bundles

Also: Bun_G; Stack of G-bundles.  
For a family of curves X over a base and a group scheme G on X, the moduli stack Bun_G assigns to a test base T the groupoid of principal G-bundles on X_T and their isomorphisms, with pullback along maps of test bases. The topology is chosen so that these bundles satisfy descent; for the relative Fargues–Fontaine curve the test objects are perfectoid spaces and Bun_G is a v-stack.

Built on: Principal G-bundle; Fargues–Fontaine curve; v-stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VStackSheavesAndLisseCategories §VS4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower); [GlobalShtukasAndFunctionFieldLanglands §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [GlobalShtukasAndFunctionFieldLanglands §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GlobalShtukasAndFunctionFieldLanglands §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower).  
Status of the work: planned for VStackSheavesAndLisseCategories, after §VS4.0.  
Needed by 9 papers (checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Stack of G-bundles on the Fargues–Fontaine curve (Bun_G on the relative Fargues–Fontaine curve, as a v-stack)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Moduli stack of principal bundles (Bun_(G,N) with level trivialization and central quotient action)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Moduli stack of principal bundles (G-bundles on a curve with trivialization along a fixed divisor D)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Moduli stack of G-bundles (bundles on the relative Fargues–Fontaine curve over perfectoid tests)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Moduli stack of bundles (bundles on a curve with prescribed level trivializations)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Moduli stack of vector bundles (GL_n vector-bundle stacks and PGL_2 quotient by the Picard stack)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Moduli stack of bundles with Iwahori level (Parahoric group schemes encoding Iwahori flags; GL_2 and the PGL_2 quotient by simultaneous Picard-stack tensoring); T-bundle stack (T=(Res_{Xprime/X} G_m)/G_m, presented by the stack quotient Pic_Xprime/Pic_X)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Moduli stack of G-bundles on the Fargues-Fontaine curve (Bun_G on the Fargues–Fontaine curve as a v-stack); Stack of P-bundles with induction maps (Bun_P for a parabolic P with induction maps p_P to Bun_G and q_P to Bun_M)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Bundle moduli stack (Bun_G on the relative Fargues–Fontaine curve)

### Néron model

A Néron model of a smooth separated K-scheme X over a Dedekind base S with function field K is a smooth separated S-scheme N with N_K≅X satisfying the Néron mapping property. This property says that every K-morphism T_K→X from a smooth S-scheme T extends uniquely to T→N; finite-type or locally finite-type conventions must be specified.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [NeronModelsAndSemistableAbelianVarieties §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties); [ReductiveGroupsPartII §RG2.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: defined in NeronModelsAndSemistableAbelianVarieties §1.2.  
Needed by 9 papers (in doubt):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Néron model (CM abelian varieties after potential good reduction)
- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Néron model (elliptic curves)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Néron model (abelian variety over a number field, including invariant differentials)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Néron model (Abelian varieties over local fields)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Néron model (abelian variety over a number field; global model over O_K, an abelian scheme after good-reduction extension)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Néron model (locally finite-type Néron models of local-field groups, especially tori)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Néron model (locally finite-type torus Néron model and its identity-component subgroup)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Néron model (connected locally finite type Néron model of a torus over O_F̆)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Néron model (Néron lft-model of a torus over breve F)

### Petersson inner product

The Petersson inner product of cusp forms with the same unitary central character is ∫φ(g)bar(ψ(g))dg over the appropriate automorphic quotient modulo center. The measure must be specified, here Tamagawa measure; decomposable vectors may be paired through compatible local invariant Hermitian forms.

Built on: Central character; Cuspidal automorphic form; Tamagawa measure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicSpectralTheoryPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (wider); [MaassForms §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MaassForms) (narrower).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §4.2.  
Needed by 9 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Petersson inner product (automorphic cusp forms and local factorizations)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Petersson pairing (vector-valued weight-d pairing with measure v^d du dv/v²)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Petersson inner product (vector-valued weight w, linear in first and antilinear in second variable)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Petersson inner product (unitary cusp forms with the paper's fixed Haar normalization and compatible local pairings)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Petersson inner product (unitary cusp forms with the paper's fixed Haar normalization and compatible local pairings)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Petersson inner product (induced cuspidal sections on A_P^infinity M_P(F)N_P(A)\G(A))
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Petersson inner product (cusp forms and compact-picture induced cuspidal sections)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Petersson pairing (bilinear contragredient pairing with character and similitude twists)
- [Alexandru Pascadi, *Large sieve inequalities for exceptional Maass forms and the greatest prime factor of $n^2+1$*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10025): as Petersson inner product (weight 0) (classical weight-0 L² inner product on Γ_0(q)\H with unnormalized measure dx dy/y²)

### Principal series representation

For a quasi-split group with Borel B=TN, a principal series is the representation induced from a character of T inflated trivially across N, in the specified smooth or archimedean category and with the chosen normalization; it may be reducible. For a general real reductive group with minimal parabolic MAN, principal series also allow a finite-dimensional representation of M together with a character of A, trivial on N. An application may restrict to irreducible principal series; in residue-characteristic coefficients use unnormalized induction, since the modulus twist need not exist.

Built on: Normalized parabolic induction; Supercuspidal representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider); [AutomorphicFormsOnReductiveGroups §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [PadicLocalLanglandsForGL2Qp §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [AutomorphicSpectralTheory §1.1 Normalized induced Hilbert families](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups §SR.2.2.  
Needed by 9 papers (checked and corrected):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Principal series and supercuspidal representation (irreducible principal series of GL₂(Q_p), contrasted with supercuspidals)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Principal series representation (SL_2(A_F), transformation χ(a)|a|^(s+1))
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Principal series representation (normalized Borel induction for GL_m and its spherical constituent)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Principal series representation (normalized minimal-parabolic induction, with irreducibility imposed in the application)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Principal series representation (unnormalized smooth induction for GL₂ over characteristic p, including reducible inductions)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Smooth principal series (unnormalized smooth induction for GL_n with modulus-character twists in the inducing character)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Unramified principal series (unramified character of an F-Borel torus; possibly reducible)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Principal series representation (finite GL_3 principal series, unnormalized induction and external products)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Principal series representation (normalized GL_N induction; specified complex archimedean characters)

### Rankin–Selberg L-function

For automorphic representations π and τ of general linear groups, their Rankin–Selberg L-function is the automorphic L-function formed from tensor products of their local Langlands parameters. Its completed version includes the archimedean factors, with central point 1/2 in the unitary normalization.

Built on: Automorphic L-function; Local Langlands parameter.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicLFunctionsAndLocalFactors §AL.3.9.4 Hecke, eigensystem and Rankin–Selberg data](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.2.3 The Rankin–Selberg local L-factor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [GrossZagierAndArithmeticHeights §6.10 Ideal-class Rankin series](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Status of the work: planned for AutomorphicLFunctionsAndLocalFactors, after §AL.3.9.4.  
Needed by 9 papers (checked):

- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Rankin–Selberg L-function (GL_n×GL_{n+1} over a number field, central point 1/2)
- [Benedict H. Gross and Don B. Zagier, *Heegner points and derivatives of L-series*, Inventiones mathematicae 84 (1986), 225–320](https://wstein.org/papers/bib/Gross-Zagier_Heegner_points_and_derivatives_of_Lseries.pdf): as Partial Rankin L-series (ideal-class partial Rankin series, equivalently inverse finite character transform of twists; not an individual Euler product); Rankin–Selberg L-function (weight-two newform twisted by an ideal-class character, sum chi(A)L_A with no averaging)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Rankin–Selberg L-function (completed product over pairs of cuspidal blocks; rank-zero factor 1)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Rankin–Selberg L-function (completed adjacent-rank tensor product, center 1/2)
- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Rankin–Selberg L-function (level-one PGL pairs; finite product and archimedean completion)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Tensor product L-function (tensor products of standard transfers of generic classical parameters)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Rankin–Selberg L-function (Degree-four Rankin L-function of f and an anticyclotomic theta series)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Rankin–Selberg L-function (adjacent ranks, automorphic center 1/2 and motivic center n)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Rankin–Selberg L-function (finite L(s,π×π̃) for cuspidal GL_n over Q and its contragredient; Weil–Deligne factors at ramified p)

### Rational polyhedral fan

Also: Rational polyhedral cone decomposition; Fan; rational polyhedral fan; complete fan; support of a fan.  
A rational polyhedral fan in a lattice vector space is a collection of rational polyhedral cones, closed under faces and with intersections equal to common faces. Its support is their union, it is nondegenerate if its cones contain no lines, and smoothness means each cone is generated by part of a lattice basis.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraCompactifications §0.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraCompactifications) (narrower); [AnalyticToricGeometry §Layer 0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/AnalyticToricGeometry) (narrower).  
Status of the work: planned for ConeComplexesAndSubdivisions, after §1.4.  
Needed by 9 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Rational polyhedral cone decomposition (arithmetic cusp cones with relatively open convention)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Admissible cone decomposition (cusp-admissible fans, arithmetic stability and finitely many orbits)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Rational polyhedral fan (Strongly convex rational fans with arithmetic compatibility)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Rational polyhedral fan (smooth rational boundary fan, locally finite and finite modulo arithmetic stabilizer)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Admissible cone decomposition (admissible cusp fans with arithmetic equivariance, finitely many orbits, and projectivity); Rational polyhedral fan (strongly convex fans locally finite on the open cusp cone)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Rational polyhedral fan (possibly infinite fans with finitely many arithmetic orbits)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Rational polyhedral cone decomposition (cone decompositions of cusp cones compatible with arithmetic stabilizers, smooth/projective choices)
- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Fan (possibly infinite fans, refinements and smooth fans)
- [Kwokwai Chan, Naichung Conan Leung, Ziming Nikolas Ma, *Smoothing, scattering and a conjecture of Fukaya*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2024.32): as Fan (complete fans and fans of non-strictly-convex cones such as localized fans τ^{-1}Σ_v)

### Reflex norm

For a Q-torus T and a cocharacter μ defined over a number field E, the reflex norm r_μ:Res_(E/Q)G_m→T is the Weil restriction of μ followed by the norm Res_(E/Q)T_E→T. Over a splitting field it sends (a_σ)_σ to the product of the conjugate cocharacters σμ(a_σ); choosing E to be the cocharacter field gives the usual reflex-field construction.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraVarieties §4.2 Reflex norm of a special torus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (narrower).  
Status of the work: planned for ShimuraVarieties, after §4.2.  
Needed by 9 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Reflex norm (cocharacter norm for the big-CM torus, with K=E)
- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Reflex norm (Q-torus and cocharacter field; reciprocity on special points)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Reflex norm (torus datum, with reciprocity inversion fixed separately)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Reflex norm (special torus cocharacter over its field of definition)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Reflex norm (rank-one CM quotient torus (Res_(E/Q)G_m)/G_m)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Reflex norm (torus cocharacter over a number field; restriction of scalars followed by norm)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Reflex norm (norm of a special-point cocharacter, with its finite-idelic map)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Reflex norm (special torus datum and Artin-reciprocity action)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical \(\ell \)-adic local systems on adjoint Shimura varieties*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01357-6): as Shimura reciprocity morphism (r_h on finite adelic points A_{E(h)}^×→T(A_f) for a special pair)

### Shimura datum of Hodge type

Also: Hodge-type Shimura datum.  
A Shimura datum is of Hodge type if it admits an injective morphism into a Siegel Shimura datum for a symplectic Q-vector space. Thus its Hodge structures can be realized inside the weight-one structures associated with polarized abelian varieties, while the embedding is additional data when used in constructions.

Built on: Shimura datum; Similitude group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraVarieties §P.1 Pure data and special pairs](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same).  
Status of the work: planned for ShimuraData, after §4.6.  
Needed by 9 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Hodge-type Shimura datum (embedding into a Siegel datum)
- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Hodge-type Shimura datum (faithful embedding into a Siegel datum)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Shimura datum of Hodge type (chosen Hodge embedding for an integral model)
- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Shimura datum of Hodge type (injective symplectic morphism of Shimura data)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Shimura datum of Hodge type (property of a datum admitting a symplectic embedding)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Shimura datum of Hodge type (Hodge embedding into GSp)
- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Shimura datum of Hodge type (embedding into a Siegel datum)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Hodge-type hermitian pair (connected Hermitian-pair formulation with chosen embedding into Sp and simply connected derived group)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Shimura datum of Hodge type (faithful embedding into a Siegel datum)

### Siegel parabolic subgroup

A Siegel parabolic is the parabolic subgroup of a classical isometry or similitude group stabilizing a maximal isotropic subspace. Its Levi contains the general linear group of that subspace and the residual anisotropic or similitude factor; in the split doubling datum it is GL_{kc}×G₀.

Built on: Isotropic flag variety; Levi quotient; Split general spin group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicLFunctionsAndLocalFactorsPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower); [ShimuraData §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower); [ThetaLiftsForDefiniteUnitaryGroups §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/ThetaLiftsForDefiniteUnitaryGroups) (narrower); [ReductiveGroups §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (narrower).  
Status of the work: planned for ReductiveGroups, after §7.3.  
Needed by 9 papers (checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Siegel parabolic subgroup (split classical and general spin groups)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Siegel parabolic subgroup (stabilizer of the last g coordinates in GSp_2g)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Siegel parabolic subgroup (maximal-isotropic stabilizer in a split skew-Hermitian unitary group and its doubled group)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Siegel parabolic subgroup (maximal isotropic n-plane in the split rank-2n unitary group)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Siegel parabolic subgroup (U(n,n), Levi Res GL_n)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Siegel parabolic subgroup (stabilizer of a maximal isotropic plane in split skew-hermitian space)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Siegel parabolic subgroup (stabilizer of a maximal isotropic plane in split skew-hermitian space)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Parabolic subgroup (general reductive parabolics; GL_n flag stabilizers and maximal block parabolics)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Siegel parabolic subgroup (block upper-triangular P=MN in U(m,m), M={m(a)}, N={n(b): b∈Herm_m}, and P_1=P∩SU(m,m))

### Steinberg representation

Also: Special representation.  
For a reductive group over a nonarchimedean local field, the Steinberg representation is the quotient of unnormalized induction of the trivial character from a minimal parabolic by the sum of inductions from strictly larger standard parabolics. For GL₂ it is C^∞(P¹(K))/constants, with action by precomposition with g⁻¹.

Built on: Smooth representation.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §The Steinberg representation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (same); [ProetaleCohomologyOfPAdicCurvesAndTowers §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups.  
Needed by 9 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Special representation and its unramified quadratic twist (GL₂ special representation and its unramified quadratic twist)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Steinberg representation (GL_n over a nonarchimedean local field)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Generalized Steinberg representation (smooth generalized special quotient for any standard parabolic, with integral or p-adic coefficients)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Generalized Steinberg representation (smooth generalized special quotient for any standard parabolic, with integral or p-adic coefficients)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Steinberg representation (smooth quotient C^∞(P¹(F))/constants and continuous Banach quotient C(P¹(F),L)/constants)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Steinberg representation (split p-adic groups)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Steinberg representation (GL_N, specified unitary normalization)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Steinberg representation (GL₂, including character twists)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Steinberg representation (Smooth PGL_2(F_x) representation on locally constant functions on P^1 modulo constants, and unramified quadratic twists)

### Supercuspidal representation

An irreducible smooth admissible representation of G(F), for a connected reductive group over a nonarchimedean local field F, is supercuspidal if it is not a subquotient of smooth parabolic induction of any smooth representation of a Levi of any proper F-parabolic. Use unnormalized induction in general coefficients; when the modulus and its chosen square root are invertible in the coefficient field, normalized induction gives the same condition.

Built on: Admissible representation; Normalized parabolic induction.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothRepresentationsOfLocalGroups §Cuspidal representations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [PadicLocalLanglandsForGL2Qp §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower); [GL2AutomorphicRepresentationsAndTransfer §R16.2.16 Supercuspidals with coefficients in a field of characteristic zero](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GL2AutomorphicRepresentationsAndTransfer) (narrower).  
Status of the work: planned for SmoothRepresentationsOfLocalGroups, after §SR.3a.1.  
Needed by 9 papers (checked and corrected):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Supercuspidal representation (nonarchimedean reductive groups; archimedean GL₁ shorthand)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Supercuspidal representation (irreducible smooth Qbar_l-representation of a p-adic reductive group)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Supercuspidal representation (irreducible smooth representation in characteristic zero)
- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Cuspidal representation (irreducible smooth complex GL_n(F) with vanishing proper Jacquet modules)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Supersingular representation (absolutely supercuspidal smooth mod-p GL₂ representations, termed supersingular; no principal-series subquotient)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Supercuspidal representation (characteristic-zero GL₂(Q_p); vanishing of the proper Jacquet module)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Supercuspidal representation (nonarchimedean reductive group)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Supercuspidal representation (GL_N over a nonarchimedean local field)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Supercuspidal representation (vanishing of all proper-parabolic Jacquet modules)

### Adèle ring

Also: Adele ring.  
For a global field F, its adèle ring A_F is the restricted product of all completions F_v with respect to the valuation rings O_v at the nonarchimedean places, with componentwise operations and restricted-product topology. Its unit group is the idèle group, topologized as the restricted product of F_v× with respect to O_v×; this topology generally differs from the subspace topology inherited from A_F.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [GlobalFields §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalFields) (same); [GlobalFields §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalFields) (same); [AutomorphicLFunctionsAndLocalFactors §AL.0.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Status of the work: defined in GlobalFields §2.2.  
Needed by 8 papers (checked):

- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Adele ring (global function field; full adèles and the distinct idèle topology)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Adèle ring (global function field)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Adele ring (adeles of a global field, especially a function field)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Adele ring (global function-field adeles over all places)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Adele ring (number-field adeles)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Adele ring of a function field (global function field, including every closed point of its smooth projective curve)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Finite adeles (finite adeles of Q and prime-to-p finite adeles)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Adèle ring (number fields and global function fields; all places, incl. those above the pole of t)

### Algebraic stack

Also: Artin stack.  
An algebraic stack is a stack in groupoids for the étale or fppf topology on schemes, with diagonal representable by algebraic spaces and a smooth surjective atlas from a scheme. The topology and any finiteness or separation assumptions are specified separately.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §1.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Status of the work: defined in SchemeAndStackFoundations §1.19.  
Needed by 8 papers (checked):

- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Algebraic stack (general)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Algebraic stack (finite quotient stacks of neat Shimura varieties)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Algebraic stack (bounded shtuka and finite-quotient algebraic stacks)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Algebraic stack (locally finite-type Deligne–Mumford stacks and the étale/lisse-étale formalism)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Algebraic stack (general)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Algebraic stack (stacks with representable diagonal and smooth atlas)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Algebraic stack (general)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Algebraic stack (stacks locally of finite type over a finite field; DM case with étale atlas)

### Automorphic representation

An automorphic representation is an irreducible admissible subquotient of the right-translation representation on automorphic forms. It is interpreted as a Harish–Chandra module at infinity and a smooth representation at finite places, or through the corresponding smooth globalization, and factors as a restricted tensor product.

Built on: Admissible representation; Automorphic form; Restricted tensor product representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicFormsOnReductiveGroups §3.2 The global algebra and automorphic representations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [ExoticMonoidalStructuresAndAbstractAutomorphicity §9.2 Fully faithful automorphic realization](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ExoticMonoidalStructuresAndAbstractAutomorphicity) (narrower).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §3.2.  
Needed by 8 papers (checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Automorphic representation (split classical groups)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Automorphic representation (reductive groups over global function fields)
- [Gal Dor, *Exotic Monoidal Structures and Abstractly Automorphic Representations for GL(2)*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Automorphic representation (function-field GL₂; subquotients of uniformly smooth automorphic functions without growth restrictions)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Automorphic representation (genuine representations of an adelic metaplectic cover)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Automorphic representation (GL_n over a number field)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Automorphic representation (GSp4 with prescribed central character)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Automorphic representation (p-adic cohomological realization on quaternionic Shimura towers)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Automorphic representation (square-integrable subrepresentations with spectral multiplicities)

### Basic σ-conjugacy class

A class b in B(G) is basic if its Newton cocharacter factors through the center of G. Equivalently the adjoint isocrystal has only slope zero; uniqueness of a basic class in a specified acceptable set is a further result, not part of this definition.

Built on: Newton point; Kottwitz set.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdmissiblePairsAndPadicHodgeStructures §1.1 G-isocrystals and basic classes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures); [BunGAndNewtonStrata §1.18 Basic sigma class](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata).  
Status of the work: defined in AdmissiblePairsAndPadicHodgeStructures §1.1.  
Needed by 8 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Basic σ-conjugacy class (general)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Basic G-isocrystal (G-isocrystal with central Newton morphism)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Basic isocrystal (reductive G)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Basic isocrystal (central slope morphism in G itself, including nonreductive G)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Basic sigma-conjugacy class (central Newton homomorphism)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Basic element (representative b whose Newton homomorphism is central)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Basic class (central Newton cocharacter)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Basic σ-conjugacy class (general)

### Bruhat–Tits building

For a connected reductive group over a complete discretely valued field, assume a compatible Bruhat–Tits valued root datum exists, as in the usual perfect-residue-field setting. Its reduced building is obtained by gluing the apartments of maximal split tori using the root-group filtrations and normalizer action; the enlarged building adds the real affine space of split central directions. Facets are determined by the affine-root walls in the reduced factor, and G(F) acts by affine building automorphisms.

Built on: Reductive group scheme; Affine apartment; Valued root datum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same); [ReductiveGroupsPartII §RG2.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Status of the work: defined in ReductiveGroupsPartII §RG2.2.1.  
Needed by 8 papers (checked and corrected):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Bruhat–Tits building (enlarged building and GL(V) graded lattice chains)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Bruhat–Tits building (enlarged local building for integral models)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Bruhat–Tits building (enlarged building and special parahorics)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Bruhat–Tits building (local buildings for parahoric models on a function-field curve)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Bruhat–Tits building (enlarged building with the real cocharacter space of the split center)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Bruhat–Tits building (enlarged buildings over Q_p and its completed maximal unramified extension)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Bruhat–Tits building (enlarged building B(G,F) of a connected reductive group over a complete discretely valued field)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Bruhat-Tits building (connected reductive G over a complete discretely valued field with perfect residue field; extended building with apartments, facets, alcoves)

### Completed scalar extension

For a locally convex E-vector space V and a continuous embedding E→F, completed scalar extension V⊗̂_E F is the Hausdorff completion of the projective locally convex tensor product. The completion and tensor topology must be specified; for general LB-spaces this is more data than algebraic scalar extension.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [LocallyAnalyticDistributions §Projective tensor and separated completion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (narrower); [AdicSpacesPartII §R0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower).  
Status of the work: planned for LocallyAnalyticDistributions, after §0.0.  
Needed by 8 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Completed scalar extension (nonarchimedean locally convex LB-spaces)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Completed base change (affinoid completed scalar extension, glued to analytic spaces)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Completed tensor product (projective completed tensor product of locally convex nonarchimedean spaces; derived version when specified)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Analytic base change (affinoid completed scalar extension glued to analytic spaces, and completed formal base change)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Completed tensor product (projective completed tensor product of locally convex nonarchimedean spaces; derived version when specified); Analytic scalar extension (affinoid completed scalar extension glued to analytic spaces, and completed formal base change)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Completed tensor product (projective completed tensor product of locally convex nonarchimedean spaces; derived version when specified); Analytic scalar extension (affinoid completed scalar extension glued to analytic spaces, and completed formal base change)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Completed tensor product (completed projective tensor product of two locally convex spaces, including weak-dual factors)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Completed tensor product (projective nonarchimedean tensor product; period-ring limits and its derived version); Analytic scalar extension (analytic base change via affinoid completed tensors and gluing)

### Density with respect to a height

Also: Density ordered by height.  
For a set X with finite bounded-height subsets X(B), the height density of S⊂X is lim_{B→∞}|S∩X(B)|/|X(B)| when this limit exists and the denominator is eventually nonzero. Lower density uses liminf, and density conditional on T⊂X replaces X(B) by T∩X(B); density one is the corresponding meaning of almost every.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ArithmeticStatisticsPartI §0.1 Counting families and relative density](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticStatisticsPartI) (wider).  
Status of the work: defined in ArithmeticStatisticsPartI §0.1.  
Needed by 8 papers (checked):

- [Tim Browning, Pierre Le Boudec, Will Sawin, *The Hasse principle for random Fano hypersurfaces*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p03): as Density ordered by height (coefficient-height ordering of projective hypersurfaces; conditional density and lower proportion)
- [Manjul Bhargava, Arul Shankar, Xiaoheng Wang, *Squarefree values of polynomial discriminants I*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Density ordered by height (general)
- [Manjul Bhargava, Arul Shankar, Xiaoheng Wang, *Squarefree values of polynomial discriminants II*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Density by height (general)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Relative natural density (Height n on squarefree positive integers in specified residue classes)
- [Amit Ghosh, Peter Sarnak, *Integral points on Markoff type cubic surfaces*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Natural density (symmetric integer height |k|; absolute and relative density of admissible parameters)
- [Peter Koymans, Djordjo Milovic, *Joint distribution of spins*, Duke Mathematical Journal (2021)](https://webspace.science.uu.nl/~koyma001/publications.html): as Relative natural density of prime ideals (prime ideals ordered by norm, relative to principal primes)
- [Alexei N. Skorobogatov, Efthymios Sofos, *Schinzel Hypothesis on average and rational points*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-2): as Density ordered by height (polynomial coefficient families and lower-density positive proportion)
- [Pär Kurlberg, Stephen Lester, *Poisson spacing statistics for lattice points on circles*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01324-1): as Relative natural density (positive integers ordered by size, density relative to the set of admissible squared radii; density-one subsequences)

### Frobenius–monodromy module

Also: (φ,N)-module; (φ,N,G_K)-module.  
Over an unramified p-adic coefficient field K_0 with Frobenius σ, a Frobenius–monodromy module is a finite-dimensional module D, with optional coefficient-field action, a bijective σ-semilinear φ and a linear nilpotent N satisfying Nφ=pφN. Descent data from a finite Galois extension, or smooth semilinear G_K-action over the union of unramified fields, commute with φ and N; a filtration is additional structure.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PadicLocalLanglandsForGL2QpPartII §4.4 Period multiplicity spaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2QpPartII) (narrower); [PadicLocalLanglandsForGL2Qp §0.2 Filtered periods, differential modules and Weil–Deligne comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicLocalLanglandsForGL2Qp) (narrower).  
Status of the work: planned for PadicLocalLanglandsForGL2Qp, after §0.2.  
Needed by 8 papers (checked):

- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Frobenius–monodromy module (rank two over L⊗Q_p^nr with smooth semilinear G_F descent)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as (phi,N,Galois)-module (rank two, with filtration supplied separately)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Frobenius–monodromy module (D_st,L and D_pst with descent, no filtration needed for the Weil–Deligne parameter)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Frobenius–monodromy module (D_st,L and D_pst with descent, N phi=p phi N)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as (phi,N)-module (p-adic Frobenius and NΦ=pΦN, retaining the noninvertible variant)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Frobenius–monodromy module (continuous topological modules; finite-dimensional and geometric Galois-equivariant cases)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Frobenius–monodromy module (continuous topological modules; finite-dimensional and geometric Galois-equivariant cases)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Frobenius–monodromy module (continuous topological modules; finite-dimensional and geometric Galois-equivariant cases)

### Good reduction

A variety over a discretely valued field has good reduction if it admits a smooth separated finite-type model over the valuation ring in the specified class of models. For proper varieties require a smooth proper model, and for abelian varieties the customary condition is an abelian-scheme model; compatibility of several models is additional data.

Built on: Arithmetic model; Abelian scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [NeronModelsAndSemistableAbelianVarieties §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower); [FaltingsFinitenessAndIsogenyTheorems §R28.5.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FaltingsFinitenessAndIsogenyTheorems) (narrower); [NeronModelsAndSemistableAbelianVarieties §1.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (narrower); [HyperellipticCurves §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (narrower); [SchemeAndStackFoundations §0.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.9a.  
Needed by 8 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Good reduction (smooth integral Shimura model at hyperspecial level, proper in the compact case)
- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Good reduction (smooth proper varieties and abelian schemes, with compatible surface-subvariety models)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Good reduction (good reduction of an abelian variety)
- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Good reduction (smooth proper models; specified embedded hypersurface model)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as Good reduction (smooth proper varieties and abelian varieties over a local field)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as Good reduction (local models and models away from S; embedded models for hypersurfaces)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Good reduction (Smooth proper varieties and abelian schemes over local valuation rings)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Good reduction (local smooth proper reduction; retain separately the stronger global projective-model hypothesis)

### Green function for a divisor

A smooth Green function for a divisor D on a complex manifold is a real smooth function g off its support such that g+log|f|² extends smoothly wherever f is a local equation of D. On an arithmetic variety require invariance under complex conjugation; the alternative log|f| convention divides g by two.

Built on: Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArakelovGeometryAndAbelianHeights §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower); [Polylogarithms §5.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Polylogarithms) (narrower); [ArakelovGeometryAndAbelianHeightsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [GrossZagierAndArithmeticHeightsPartII §12.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [GrossZagierAndArithmeticHeights §2.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower); [GrossZagierAndArithmeticHeights §2.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Status of the work: planned for ArakelovGeometryAndAbelianHeights, after §1.8.  
Needed by 8 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Green function (smooth conjugation-invariant Green function with log|f|² convention)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Green current (higher-codimension Green currents normalized for homologically trivial cycles)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Green current (codimension-r Green current, with divisor Green functions as the r=1 case)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Green current (Green currents in arbitrary codimension; dd^c g+δ_Z smooth, harmonic choice for trivial classes)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Green current (Green currents in arbitrary codimension; dd^c g+δ_Z smooth, harmonic choice for trivial classes)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Green current (Green currents in arbitrary codimension; dd^c g+δ_Z smooth, harmonic choice for trivial classes)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Green function for a divisor (divisor Green function with logarithmic singularity, dd^c[g]+δ_Z=[ω], dd^c=(i/2π)∂∂̄; admissible when ω is harmonic)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Green current (Garcia–Sankaran superconnection Green current g_{T,y} (modified) for special cycles Z(T)_C, with linear invariance)

### Hasse–Weil L-function of an abelian variety

For an abelian variety A over a global field, its finite Hasse–Weil L-function is the Euler product of det(1−q_v⁻ˢFrob_v^geom on H¹_et(A_Kbar,Q_ℓ)^{I_v})⁻¹, using ℓ different from the residue characteristic. It is initially defined in a right half-plane, and a value elsewhere means its analytic continuation when one has been established.

Built on: Frobenius element; Tate-module Galois representation.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [PeriodsAndSpecialValues §PS.1.8 Hasse–Weil completions of abelian varieties](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PeriodsAndSpecialValues) (narrower); [PotentialModularityAndCompatibleSystems §1.15 L-functions and archimedean factors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialModularityAndCompatibleSystems) (narrower); [ModularityAndLanglandsExtensions §4.17 The completed symmetric power L-function `Λ(Sym^n E, s)`](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (narrower).  
Status of the work: defined in PeriodsAndSpecialValues §PS.1.8.  
Needed by 8 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Elliptic Hasse–Weil L-function at the central point (elliptic curves over Q evaluated at 1); Hasse–Weil L-function of an abelian variety (modular abelian varieties and quadratic base change)
- [Benedict H. Gross and Don B. Zagier, *Heegner points and derivatives of L-series*, Inventiones mathematicae 84 (1986), 225–320](https://wstein.org/papers/bib/Gross-Zagier_Heegner_points_and_derivatives_of_Lseries.pdf): as Hasse–Weil L-function (elliptic curve over Q, including bad Euler factors and modular analytic continuation)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Hasse–Weil L-function (H1 of an abelian surface; geometric Frobenius, arithmetic s-normalization); Completed Hasse–Weil L-function (Completed abelian-surface function N^(s/2) Gamma_C(s)^2 L(s), center 1)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Hasse–Weil L-function (Elliptic curves over Q or an imaginary quadratic field; center 1); Analytic continuation of a Hasse–Weil L-function (Analytic continuation near s=1 for CM elliptic curves)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Hasse–Weil L-function (Elliptic-curve Euler product and its established continuation)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Elliptic curve L-function (elliptic curve over Q; arithmetic central point s=1)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Completed symmetric power L-function (completed symmetric powers of elliptic H¹)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Symmetric power L-function (finite symmetric-power L-function of an elliptic curve); Completed symmetric power L-function (symmetric-power completion with gamma and conductor factors)

### Local epsilon factor

Fix a nontrivial continuous additive character, a positive Haar measure, and geometric reciprocity. For a finite-dimensional smooth complex Weil representation, the epsilon constant is characterized by the rank-one Tate functional equation, multiplicativity, measure scaling, and induction for virtual representations of dimension zero; induction in arbitrary dimension includes the Langlands lambda factor. At a nonarchimedean place put T=q^(−s) and epsilon(s,(r,N),psi,dx)=epsilon(s,r,psi,dx) det(−T r(Phi) | V^I/(ker N)^I), where Phi is geometric Frobenius and epsilon(s,r) uses the matching norm twist.

Built on: Weil–Deligne representation; Local functional-equation gamma factor.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [ArtinRepresentations §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArtinRepresentations) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.1.4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.1.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [AutomorphicLFunctionsAndLocalFactors §AL.3.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower).  
Status of the work: defined in ArtinRepresentations §2.4.  
Needed by 8 papers (checked and corrected):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Local epsilon factor of a pair (tensor-product parameters and Rankin–Selberg pairs)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Local epsilon factor (Langlands–Shelstad normalization from rank-one Fourier functional equations)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Local epsilon factor (general)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Local epsilon factor (general)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Local epsilon factor (virtual torus character modules; self-dual measure and KS12 normalization)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Local epsilon factor (Weil–Deligne and GL_n factors in unitary normalization)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Local epsilon factor (Deligne–Langlands factor with Tate twist; paper writes the inverse gamma ratio at its chosen point)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Local epsilon factor (GL_n Godement–Jacquet functional-equation factor)

### Locally constant sheaf

Also: Local system; Lisse sheaf; lisse sheaf; lisse object; smooth local system; QLisse.  
A sheaf F on a site is locally constant if every object has a covering on whose members the restriction of F to the corresponding slice site is isomorphic to a constant sheaf, namely a sheafification of a constant presheaf. When the site has a terminal object, it suffices to impose this on a covering of that object; module-valued versions may separately require finite-type or finite-free constant values. Adic lisse coefficient systems are defined through compatible finite-level locally constant systems, rather than by treating the adic coefficient field as a discrete constant sheaf.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleCohomologyFoundations §F.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ComplexComparisonPartII §C5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ShimuraVarietiesPartII §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower).  
Status of the work: planned for EtaleCohomologyFoundations, after §F.4.5.  
Needed by 8 papers (checked and corrected):

- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Locally constant sheaf (étale torsion module sheaves with finitely generated stalks)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Finite étale local system (finite etale sheaf of sets, F_p-vector spaces or p-primary groups)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Finite étale local system (finite étale F_p or p-primary coefficient sheaf)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Local system (finite free étale coefficient systems and compatible adic systems)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Étale local system (lisse finite-rank Qbar_ell-sheaves and group-valued variants)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Locally constant sheaf (étale-locally constant sheaves of finite modules)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Local system (sheaves of finite-rank Z- or Q-modules on a topological space; monodromy description; local subsystems)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Lisse sheaf (finite-rank regular-singular flat bundles in the characteristic-zero D-module sheaf theory, and QLisse)

### Orbital integral

For gamma in a locally compact group G with centralizer G_gamma and compatible invariant measures, the orbital integral of f is O_gamma(f)=integral_(G/G_gamma) f(g gamma g^(-1)) d(gG_gamma) whenever it converges. Equivalently use G_gamma\G with f(g^(-1)gamma g); Haar measures on both G and its centralizer determine the quotient normalization.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicSpectralTheory §6.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [EndoscopicTransferAndUnitaryTraceComparisonPartII §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparisonPartII) (narrower); [GrossZagierAndArithmeticHeightsPartII §9.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower).  
Status of the work: planned for AutomorphicSpectralTheory, after §6.9.  
Needed by 8 papers (checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Orbital integral (finite-place orbital integrals of hyperspecial characteristic functions)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Orbital integral (nilpotent Lie algebra orbit, with Fourier-transform measure)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Orbital integral (strongly regular semisimple group elements)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Orbital integral (strongly regular group elements; stable sums with compatible measures)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Orbital integral (Hermitian Lie algebras and relative unitary symmetric-space orbits)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Orbital integral (ordinary and stable orbital integrals at regular semisimple elements)
- [Hiraku Atobe, Masao Oi, Seidai Yasuda, *Local newforms for generic representations of unramified odd unitary groups and the Fundamental Lemma*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0057): as Orbital integral (ordinary orbital integrals on U_N and θ-twisted ones on GL_N(E), at strongly regular semisimple elements)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Orbital integral (relative orbital integrals for the Jacquet–Rallis actions: ∫_H f(h·x)dh on the unitary side, ω_L(x)∫_H f′(h·x)η(det h)|det h|^s dh on the symmetric side)

### Ordinary Galois representation

A p-adic Galois representation is ordinary of specified weights if its restriction at each p-adic place admits a full invariant flag with one-dimensional graded characters having those algebraic inertia weights up to finite-order characters. With reciprocity sending uniformizers to geometric Frobenius, the convention here requires ψ_{v,i}(Art_v(x))∏_τ τ(x)^{λ_{τ,n−i+1}+i−1} to have finite order on local units.

Built on: Hodge–Tate representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [LocalGaloisDeformationRings §0.2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocalGaloisDeformationRings) (wider); [PotentialAutomorphyInfrastructurePartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PotentialAutomorphyInfrastructurePartII) (same).  
Status of the work: planned for LocalGaloisDeformationRings, after §0.2.1.  
Needed by 8 papers (checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Ordinary Galois representation (p-adic local restrictions with algebraic character flags)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Ordinary Galois representation (full flag with weight λ; potential semistability imposed separately)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Ordinary Galois representation (GL2 with cyclotomic-times-unramified and unramified graded characters)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Ordinary representation (GSp4 ordinary type (j,2), isotropic unramified plane and distinct residual unit roots)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Ordinary Galois representation (ordered full flag; Thorne weight and geometric reciprocity convention)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Ordinary Galois filtration (chosen rank-two ordinary line and quotient, including line subbundles in families)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Ordinary Galois representation (weight-two rank-two convention with ε^(-1) on the subline)
- [Lie Qian, *Potential automorphy for GL_n*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Ordinary representation (full flag with locally algebraic inertial characters)

### Rational Dieudonné module

Let k be a perfect field of characteristic p>0 and G a p-divisible group over k. Its contravariant rational Dieudonné module is M(G)[1/p] over W(k)[1/p], with its semilinear Frobenius; in the covariant Tate-module normalization take its isocrystal dual, equivalently invert p in the usual covariant module and replace F by F/p. In this latter normalization the slopes of mu_(p-infinity) and Q_p/Z_p are −1 and 0, respectively.

Built on: p-divisible group; Frobenius module.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (same); [FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FiniteFlatGroupsAndIntegralPadicHodgeTheory) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §7.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [PELModuliPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Status of the work: defined in FiniteFlatGroupsAndIntegralPadicHodgeTheory §R07.2.20.  
Needed by 8 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Rational Dieudonné module (covariant convention divided by p; μ_p∞ has Frobenius p^(−1))
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Relative Dieudonné module (integral covariant relative Dieudonne module with FV=VF=pi_0; Lie=M/VM)
- [Mark Kisin, *Mod p points on Shimura varieties of abelian type*, Journal of the American Mathematical Society (2017)](https://people.math.harvard.edu/~kisin/preprints.html): as Dieudonné module (integral contravariant module over W(k), then invert p)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Dieudonne module (integral contravariant module over W(k), then invert p)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Dieudonne module (integral contravariant module over W(k), then invert p)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Dieudonné isocrystal (rational Dieudonné isocrystal, conventional positive Newton slopes; relative formal-module variant where specified)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Dieudonné isocrystal (rational Dieudonné isocrystal, conventional positive Newton slopes; relative formal-module variant where specified)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Rational Dieudonné module (dual of contravariant rational Dieudonné module; slopes in [−1,0])

### Relative de Rham period sheaf

On the pro-étale site of a p-adic analytic space, the relative de Rham period sheaf B_dR⁺ is obtained on perfectoid affinoids by completing A_inf[1/p] along the kernel of its Fontaine map to the completed structure sheaf. It has filtration t^iB_dR⁺ and a localized version B_dR=B_dR⁺[1/t], compatible under restriction.

Built on: Perfectoid space; Pro-étale site; de Rham period ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HodgeTateAndCanonicalSubgroups §7.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [AInfCohomology §AI.3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology); [RelativeFarguesFontaine §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeFarguesFontaine) (narrower); [HodgeTateAndCanonicalSubgroups §7.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [HodgeTateAndCanonicalSubgroups §7.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [AInfCohomology §AI.0:period-comparison.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower).  
Status of the work: planned for AInfCohomology, after §AI.3.1.  
Needed by 8 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Relative de Rham period sheaf (period lifts over an infinite-level modular curve)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as De Rham period sheaf (Frobenius-shifted Fontaine map theta composed with phi^(-1), and O B_dR with connection)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Period sheaf (B_dR^+ and B_dR on perfectoid untilts with v-descent)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as De Rham period sheaf (structural O B_dR, its connection, saturated filtration and gr^0)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as de Rham period sheaf (nonstructural B_dR^+ and B_dR on the analytic pro-étale site); Structural de Rham period sheaf (structural O B_dR over a discretely valued ground field)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Relative de Rham period ring (values B_dR⁺(R♯), B_dR(R♯) on an affinoid perfectoid untilt, including characteristic-p untilts and O-Witt vectors)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as De Rham period sheaves (B^+_dR, B_dR and logarithmic OB^+_dR,log, OB_dR,log, OC_log on the pro-Kummer-étale site)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as de Rham period ring (values B_dR^+(R) and B_dR(R) on perfectoid F-affinoids R)

### Relative dualizing sheaf of a curve

Also: Relative canonical bundle.  
For a flat Gorenstein relative curve, the relative dualizing sheaf is the invertible sheaf in its relative dualizing complex. On a smooth curve it is Ω¹, while on a nodal fiber it is described on the normalization by differentials with at most simple poles at the branches of each node and residues summing to zero.

Built on: Kähler differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [StableReduction §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [SchemeAndStackFoundations §2.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Status of the work: defined in SchemeAndStackFoundations §2.20.  
Needed by 8 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Relative canonical bundle (smooth and nodal stable relative curves)
- [George Boxer, Vincent Pilloni, *Higher Hida theory for Siegel modular forms*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-1): as Canonical bundle (top differential line on a smooth variety of dimension d)
- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Canonical divisor (canonical divisor of a smooth variety of arbitrary dimension)
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Canonical bundle (canonical line bundle of smooth varieties, especially K3 surfaces)
- [Frank Calegari, David Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Inventiones Mathematicae (2018)](https://math.uchicago.edu/~fcale/research.html): as Relative dualizing sheaf (Smooth or nodal relative curves; opposite-residue description)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Relative dualizing sheaf (proper flat curves; invertible on the semistable/Gorenstein models used here)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Canonical bundle (canonical line of a smooth surface, exterior square of differentials)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Relative dualizing sheaf (pure-dimensional embeddable lci morphism; det L and dualizing shift)

### Rosati involution

For a polarization λ:A→A∨, the Rosati involution on End(A)⊗Q is f↦λ⁻¹f∨λ. The inverse is taken in the isogeny category, so principalness is not required.

Built on: Dual abelian scheme; Principal polarization.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AbelianSchemesAndArithmeticModuli §A3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower).  
Status of the work: being added to AbelianSchemesAndArithmeticModuli (§A6.43) in [pull request #6292](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6292) (open).  
Needed by 8 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Rosati involution (PEL polarizations)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Rosati involution (general)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Rosati involution (adjoint involution on rational endomorphisms, including relative formal-module duality)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Rosati involution (Rosati involution for polarized abelian schemes with O_B-action)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Rosati involution (polarization or positive rational quasi-polarization compatible with O_K)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Rosati involution (polarization with imaginary-quadratic conjugation compatibility)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Rosati involution (Adjoint on rational endomorphisms of a principally quasi-polarized p-divisible group)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Rosati involution (quasi-polarized abelian schemes and p-divisible groups; Hermitian pairings x^†y on Hom(A_0,A))

### Self-dual lattice

Also: Unimodular lattice.  
For a lattice L in a vector space with nondegenerate pairing valued in the fraction field of R, its dual is L#={x:⟨x,L⟩⊂R}. It is self-dual if L=L#, equivalently the pairing on L is perfect; the coefficient ring and pairing must be specified.

Built on: Skew-Hermitian form.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [GeometryOfNumbersAndQuadraticArithmetic §2.7 Hermitian lattices](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometryOfNumbersAndQuadraticArithmetic) (narrower); [PELModuli §M0.4 Symplectic O-lattices and their duals](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [HermitianFormsAndLattices §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (narrower).  
Status of the work: defined in GeometryOfNumbersAndQuadraticArithmetic §2.7.  
Needed by 8 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Self-dual lattice (O_F-lattice under its Z-valued trace alternating pairing)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Unimodular hermitian lattice (hermitian pairing duality, not trace-form duality)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Self-dual lattice (integral hermitian lattice equal to its hermitian dual)
- [Spencer Leslie, *The endoscopic fundamental lemma for unitary Friedberg–Jacquet periods*, Annals of Mathematics 201 (2025), no. 3](https://annals.math.princeton.edu/2025/201-3/p01): as Self-dual lattice (valuation-ring duality on Hermitian lattices)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Unimodular lattice (self-duality for the Z-valued trace pairing)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Self-dual lattice at a prime (quadratic or Hermitian lattice after tensoring with Z_p)
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as Self-dual lattice (self-duality of quadratic lattices after localization at p)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Self-dual lattice (Hermitian O_F-dual, rather than a trace dual, over an unramified quadratic extension)

### Smooth vector

Also: Smooth vector of a representation; Gårding smooth vector.  
A smooth vector of a Lie-group representation is a vector whose orbit map is infinitely differentiable. For a totally disconnected group the analogous condition is that the orbit map be locally constant, equivalently that its stabilizer be open.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [AutomorphicFormsOnReductiveGroups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [SmoothRepresentationsOfLocalGroups §SR.0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [AutomorphicFormsOnReductiveGroups §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower).  
Status of the work: defined in AutomorphicFormsOnReductiveGroups §2.7.  
Needed by 8 papers (checked):

- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Smooth vector (real Lie groups and nonarchimedean local groups)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Smooth Galois-equivariant Hom (smooth vectors in continuous Hom_Qp(V,B_st) under conjugation by G_K; pointwise topology)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Adelic smooth function (right-regular functions on adelic groups and quotients)
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_n(Z)*, Journal of the American Mathematical Society (2025)](https://math.uchicago.edu/~fcale/research.html): as Smooth vector (adelic GL_n: smooth at infinity and open compact stabilizer finitely)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Smooth vector (archimedean derived action and nonarchimedean open stabilizers)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Smooth adelic function (right-regular functions on X_P: smooth at the archimedean places and invariant under a compact open of the finite adeles; over function fields invariant under an open subgroup)
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_{h}(𝐙)*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1050): as Smooth adelic function (functions on GL_n(A): smooth in the real variable, right-invariant under a compact open subgroup of GL_n(A_f))
- [Dmitry Faifman, Georg C. Hofstätter, *Convex valuations from Whitney to Nash*, Duke Mathematical Journal 174 (2025), no. 14](https://doi.org/10.1215/00127094-2025-0012): as Smooth vector (GL(V) acting on the Banach space Val(V))

### Split general spin group

Also: Split GSpin group; General spin group of a split quadratic form.  
For c>2 over a field of characteristic different from two, the split general spin group is the central extension (G_m×Spin_c)/μ₂, with μ₂ embedded diagonally and Spin_c the spin group of a split nondegenerate quadratic form. Equivalently it is the even Clifford group of that form; the low-rank convention here is GSpin₀=GSpin₁=G_m and GSpin₂=G_m².

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroups §9B.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (wider); [AutomorphicLFunctionsAndLocalFactorsPartII §0.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower).  
Status of the work: defined in ReductiveGroups §9B.7.  
Needed by 8 papers (checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as General spin group (split groups of both parities, including ranks zero and one)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Spinor similitude group (GSpin of a possibly nonsplit rational quadratic space)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as General spin group (GSpin of an arbitrary rational quadratic space, including anisotropic planes)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as General spin group (GSpin of a nondegenerate quadratic space and integral self-dual lattice model)
- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as General spin group (split Clifford models with scalar norm as similitude)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as General spin group (GSpin of a possibly nonsplit quadratic space)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as General spin group (possibly nonsplit quadratic module and integral Clifford group over Z_(p))
- [Ananth N. Shankar, Arul Shankar, Yunqing Tang, Salim Tayou, *Exceptional jumps of Picard ranks of reductions of K3 surfaces over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70?pageNum=2): as General spin group (possibly nonsplit rational quadratic spaces via the even Clifford algebra)

### ℓ-adic étale cohomology

Also: l-adic cohomology representation.  
For ℓ invertible on X, ℓ-adic étale cohomology is obtained from the compatible systems of étale sheaves Z/ℓ^n by derived inverse limit, and Q_ℓ-cohomology by inverting ℓ. For a finite-type scheme over a field the geometric groups H_et^i(X_kbar,Q_ℓ) carry the natural continuous Galois action; under the usual finiteness hypotheses they equal (lim_n H_et^i(X_kbar,Z/ℓ^n))⊗Q_ℓ.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [EtaleCohomologyFoundations §F.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [EtaleCohomologyFoundations §F.4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [GaloisActionOnEtaleCohomology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology) (narrower).  
Status of the work: defined in EtaleCohomologyFoundations §F.4.2.  
Needed by 8 papers (checked):

- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as l-adic cohomology representation (geometric cohomology with its Galois action)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as ℓ-adic étale cohomology (geometric rational ℓ-adic cohomology with Galois action)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as ℓ-adic étale cohomology (geometric rational ℓ-adic cohomology with Galois action)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as l-adic cohomology representation (Geometric cohomology with Galois action; H1 dual to Tate module)
- [Ashay A. Burungale, Ye Tian, *A rank zero p-converse to a theorem of Gross–Zagier, Kolyvagin and Rubin*, Annals of Mathematics 203 (2026), no. 1](https://annals.math.princeton.edu/2026/203-1/p01): as Étale cohomology (Étale sheaf cohomology on cyclotomic arithmetic schemes; integral and rational coefficients)
- [Daniel Disegni, *The universal p-adic Gross–Zagier formula*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-2): as Étale cohomology (etale cohomology with local systems; homology indexed by duality)
- [Yifeng Liu, Yichao Tian, Liang Xiao, Wei Zhang, Xinwen Zhu, *On the Beilinson–Bloch–Kato conjecture for Rankin–Selberg motives*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as ℓ-adic étale cohomology (coefficient-field and residual realizations with Galois and Hecke actions)
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as l-adic etale cohomology with Tate twist (H^i_et(X,Z_ℓ(j)) as inverse limit; continuous cohomology agreement); Galois action on the cohomology of the geometric fibre (Galois action on H^i_et(X_k̄,Z_ℓ(j)) and its invariants)

### Algebraic fundamental group of a reductive group

Also: Algebraic fundamental group.  
For a connected reductive group G with maximal torus T over a separable closure, its algebraic fundamental group is π_1(G)=X_*(T)/ZΦ∨, the cocharacter lattice modulo the coroot lattice. The quotient has a canonical Galois action independent of choices, and π_1(G)_Γ denotes its coinvariants.

Built on: Abstract root datum of a reductive group.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (same).  
Status of the work: defined in ReductiveGroupsPartII §RG2.1.5.  
Needed by 7 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Algebraic fundamental group (Galois coinvariants for the Kottwitz map)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Algebraic fundamental group (cocharacter lattice modulo coroot lattice)
- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Algebraic fundamental group (pi_1(G^der) and its finite order)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Algebraic fundamental group (geometric cocharacter lattice modulo coroots)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Algebraic fundamental group (cocharacters modulo coroots, with Galois coinvariants)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Algebraic fundamental group (based-root-datum Galois action and finite derived-group fundamental group)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Algebraic fundamental group (π_1(G) with based Γ-action from a quasi-split inner form)

### Arithmetic degree

For a metrized line bundle on Spec O_K, its arithmetic degree is Σ_v finite ord_v(s)log N(v)−Σ_σ log||s||_σ for any nonzero rational section s. The sum over embeddings includes both members of a complex pair, and the product formula makes the answer independent of s.

Built on: Hermitian algebraic line bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArakelovGeometryAndAbelianHeights §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (same); [ArakelovGeometryAndAbelianHeights §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights); [ArakelovGeometryAndAbelianHeights §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights).  
Status of the work: planned for ArakelovGeometryAndAbelianHeights, after §1.11.  
Needed by 7 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Arithmetic degree (line bundles on Spec O_K)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Arithmetic degree (unnormalized degree on Spec O_K)
- [Gal Binyamini, *Point counting for foliations over number fields*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Arakelov degree (rank-one O_K-module, unnormalized)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Arithmetic degree (unnormalized degree over Spec O_K, sum over all complex embeddings)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Arithmetic degree (proper arithmetic curve with consistent conjugate-embedding normalization)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Arithmetic degree (unnormalized Arakelov degree over Spec O_K, extended Q-linearly to rational line bundles)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Arakelov degree of a Hermitian line bundle (reduced one-dimensional DM stacks proper flat over O_K[1/N], values in R/Σ_{p|N}Q·log p)

### Beilinson–Drinfeld affine Grassmannian

Also: Global affine Grassmannian; Integral Beilinson–Drinfeld Grassmannian; Beilinson–Drinfeld Grassmannian.  
For a smooth relative curve C and a smooth affine group scheme G on C, the Beilinson–Drinfeld Grassmannian over C^I classifies sections x_i, a G-torsor, and a trivialization off the union of their graphs; iterated versions retain a chain of modifications. Equivalently it is a modification functor on the corresponding formal disks with trivialization on punctured disks, and the integral mixed-characteristic version uses untilt/Cartier-divisor disks over Spd(O_E), with de Rham generic disks and Witt-vector special disks; its topology and representing category are specified separately.

Built on: Principal G-bundle; Modification of a principal bundle; Ind-scheme; de Rham affine Grassmannian; Untilt of a perfectoid space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [GlobalShtukasAndFunctionFieldLanglands §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [GeometricSatakeAndFusion §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [GeometricSatakeAndFusion §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Status of the work: planned for GeometricSatakeAndFusion, after §0.31.  
Needed by 7 papers (checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Global affine Grassmannian (one moving point on the affine line over O_F, parahoric interpolation)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Integral Beilinson–Drinfeld Grassmannian (integral mixed-characteristic modification v-sheaf)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Beilinson–Drinfeld affine Grassmannian (multi-leg and iterated Grassmannian over a curve)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Affine flag variety (fixed-point Iwahori group-scheme fiber, the left quotient I\LG; relative Grassmannian-to-flag degeneration); Affine Grassmannian (one fixed point on the curve, constant GL_n, left quotient of Laurent loops by power-series loops)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Beilinson–Drinfeld Grassmannian (multiple legs over X^I, with collision and factorization)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Beilinson-Drinfeld Grassmannian (B_dR^+ version over Div^(d) / Div^I of the Fargues–Fontaine curve)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as B_dR^+-affine Grassmannian (one leg over Spd O_E, parahoric 𝒢 (v-sheaf Gr_{𝒢,O_E}); generic fibre B_dR^+ Grassmannian, special fibre Witt-vector affine flag variety; power-series version in equal characteristic)

### Completed cohomology

Also: Emerton completed cohomology.  
For a tower Y(K^pK_p) at fixed tame level, completed cohomology is H̃^i(K^p,Z_p)=lim_m colim_{K_p}H^i(Y(K^pK_p),Z/p^m), with the inverse-limit topology. Coefficients in E are obtained by tensoring over Z_p with E; replacing Y by a compactification or using compact supports gives distinct variants.

Built on: Modular curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [CompletedCohomologyPartII §2.1 Completed cohomology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyPartII) (same); [CompletedCohomologyPartII §2.2 Derived completed tower](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CompletedCohomologyPartII) (wider).  
Status of the work: planned for CompletedCohomologyPartII, after §2.1.  
Needed by 7 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Completed cohomology (degree one for a modular-curve tower)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Completed cohomology (localized central-isotypic quaternionic H¹ or definite H⁰)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Completed cohomology (degree zero at fixed tame level with integral coefficient modules)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Completed cohomology (Derived completed étale cohomology; open, toroidal and compact-support variants)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Completed cohomology (direct limit over p-level before inverse limit over p-power coefficients; compact-support variant)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Completed cohomology (integral étale completed cohomology of a Shimura variety tower at tame level K^p, no inversion of p)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Completed cohomology (completed cohomology and its compactly supported variant of Shimura varieties, with G(Q_p) and Galois actions; rational version by inverting p)

### Cyclotomic period

Also: Fontaine’s t; Fontaine period.  
Choose a generator ε=(1,ζ_p,ζ_(p²),...) of the inverse system of p-power roots of unity and put μ=[ε]−1 in A_inf. The cyclotomic period is t=log[ε]=Σ_(j≥1)(−1)^(j+1)μ^j/j in B_dR^+ (also in A_cris); it satisfies g(t)=χ_cyc(g)t and φ(t)=pt, and replacing ε by ε^a for a∈Z_p^× replaces t by at.

Built on: Fontaine period ring A_inf; de Rham period ring; Crystalline period ring; Étale Tate twist.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PadicPeriodRings §4.3 Completion and the integral logarithmic period](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (same).  
Status of the work: defined in PadicPeriodRings §4.3.  
Needed by 7 papers (checked):

- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Cyclotomic period (fixed compatible primitive p-power roots of unity)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Cyclotomic period (fixed compatible primitive p-power roots of unity)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Cyclotomic period (fixed compatible primitive p-power roots of unity)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Cyclotomic period (t=log[epsilon], with choice-independent inversion and filtration)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Period t (Fontaine t and its choice-independent filtration/localization)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Cyclotomic period (t=log[epsilon], Galois character chi_cyc and Frobenius multiplier p)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as Fontaine period (cyclotomic logarithm t, with φ(t)=pt and g(t)=χ_cyc(g)t)

### Derived adic completion

Also: Derived adic completeness; Derived completion.  
For I=(x₁,…,x_r) in A, derived I-completion of M is Rlim_n(M⊗^L_A K_A(x₁^n,…,x_r^n)), with Koszul complexes in degrees −r through zero. An object is derived complete if its completion map is an equivalence, equivalently RHom_A(A[1/x_j],M)=0 for every j; under weak proregularity, including the bounded-torsion principal cases here, completion is also Rlim_n(M⊗^L_A A/I^n).

Built on: Derived tensor product; Derived inverse limit.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DerivedModuleAlgebra §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (same); [DerivedModuleAlgebra §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (same); [GeneralizedCohomology §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeneralizedCohomology) (narrower).  
Status of the work: defined in DerivedModuleAlgebra §1.3.  
Needed by 7 papers (checked):

- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived adic completeness (derived J-complete objects for finitely generated J)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived adic completeness (derived J-complete objects)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Derived adic completion (derived p-completion and completed tensor products)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived completion (principal p-completion of period sheaves; generator/Koszul convention for general ideals)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Derived completion (derived completion via Koszul approximations, including torsion rings)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Derived completion (derived p-completion of complexes and spectra)
- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as p-completion of a spectrum (p-completion of spectra as holim_n cofib(p^n))

### Discrete series representation

Also: Square-integrable representation; Discrete-series representation.  
An irreducible unitary representation of a reductive local group is square integrable modulo center if its matrix coefficients are square integrable on G/Z with the fixed unitary central character. These are the discrete series modulo center, equivalently discrete summands of the corresponding central-character regular representation; when the center is compact this is ordinary discrete series in L²(G).

Built on: Matrix coefficient; Central character.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups); [AutomorphicFormsOnReductiveGroups §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups §SR.3.3.  
Needed by 7 papers (checked):

- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Discrete series representation (real reductive groups, especially finite-center split semisimple groups)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Discrete-series representation (local function-field groups, square integrable modulo center)
- [Wee Teck Gan, Michael Harris, Will Sawin, Raphaël Beuzart-Plessis, *Local parameters of supercuspidal representations*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Discrete series representation (square integrability modulo center; essentially discrete twists)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Discrete series representation (G_2 and classical groups; essential square integrability)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Square-integrable representation (GL_n over local fields; square-integrability modulo center)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Discrete series representation (real reductive group with fixed central character)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Discrete-series representation (discrete series modulo center)

### Drinfeld upper half-space

Also: Drinfeld upper half-plane.  
For a nonarchimedean local field K, Drinfeld upper half-space of dimension d is P^d_an with all K-rational hyperplanes removed. It has the natural PGL_{d+1}(K)-action; when d=1 this is the upper half-plane P¹_an\P¹(K).

Built on: Adic analytification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ProetaleCohomologyOfPAdicCurvesAndTowers §Layer 6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §12.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: planned for ProetaleCohomologyOfPAdicCurvesAndTowers, after Layer 6.  
Needed by 7 papers (checked):

- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Drinfeld upper half-plane (dimension one over Q_p, base changed to C)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Drinfeld half-space (dimension d over K; base change to C removes only K-rational hyperplanes)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Drinfeld symmetric space (dimension d over K; base change to C removes only K-rational hyperplanes)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Drinfeld upper half-plane (dimension one; fractional-linear GL₂ action)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Drinfeld upper half-plane (dimension one; fractional-linear GL₂ action)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Drinfeld upper half-plane (dimension one; fractional-linear GL₂ action)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Drinfeld upper half-space (P^(n-1) minus all k-rational hyperplanes)

### Frobenius element

Also: Arithmetic Frobenius; Geometric Frobenius.  
For a local field with residue field F_q, arithmetic Frobenius is x↦x^q in the unramified Galois quotient, and geometric Frobenius is its inverse. A Frobenius element is a lift of the specified one to a decomposition group, determined modulo inertia and, globally, up to conjugacy.

Built on: Local field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [EtaleCohomologyFoundations §F.0.A2 The arithmetic fundamental-group sequence](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ReductiveGroupsPartII §RG2.0.4 the completed maximal unramified extension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [ArithmeticGaloisRepresentations §2.1 Decomposition groups](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations).  
Status of the work: defined in ArithmeticGaloisRepresentations §2.1.  
Needed by 7 papers (checked):

- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Geometric Frobenius (geometric Frobenius in L-functions)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Frobenius element (arithmetic Frobenius in a Hecke polynomial)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Geometric Frobenius (geometric residue Frobenius and its decomposition-group lifts)
- [Amina Abdurrahman, Akshay Venkatesh, *Symplectic L-functions and symplectic Reidemeister torsion (mod squares)*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-3): as Geometric Frobenius (geometric Frobenius over a finite field and at closed points)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical \(\ell \)-adic local systems on adjoint Shimura varieties*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01357-6): as Geometric Frobenius (geometric Frobenius at closed points with finite residue field, in π_1 up to conjugacy)
- [Alexander Smith, *The distribution of ℓ^{∞}-Selmer groups in degree ℓ twist families I*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1062): as Frobenius element (arithmetic Frobenius in G_{F,p̄}, determined modulo inertia)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Arithmetic Frobenius (automorphism σ of breve F: continuous extension of arithmetic Frobenius of F^ur)

### Hermitian algebraic line bundle

Also: Continuous hermitian line bundle.  
A hermitian algebraic line bundle on an arithmetic scheme is an algebraic line bundle with a norm on every complex fiber varying continuously and invariant under complex conjugation. Smoothness or semipositivity of the metric is an additional condition, and isometries must preserve both the algebraic bundle and its metrics.

Built on: Complex analytification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArakelovGeometryAndAbelianHeightsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (narrower); [ArakelovGeometryAndAbelianHeights §1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower); [ArakelovGeometryAndAbelianHeights §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeights) (narrower).  
Status of the work: planned for ArakelovGeometryAndAbelianHeights, after §1.11.  
Needed by 7 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Continuous hermitian algebraic line bundle (continuous conjugation-invariant metrics)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Hermitian line bundle (smooth metrics and étale descent on arithmetic stacks)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Hermitian line bundle (invertible O_K-module with conjugation-invariant archimedean norms)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Smooth hermitian line bundle (smooth conjugation-invariant metric on an arithmetic model)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as Hermitian line bundle (smooth conjugation-invariant metrics, including descent on arithmetic stacks)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Hermitian line bundle (smooth conjugation-invariant metrics; arithmetic first Chern class (div s,−log||s||²))
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Hermitian line bundle on an arithmetic variety (smooth conjugation-invariant Hermitian line and vector bundles on flat finite-type DM stacks over a Gillet–Soulé arithmetic ring)

### Hermitian lattice

Fix a quadratic extension E/F with its involution and an involution-stable integral subring O_E with fraction field E, for example the ring of integers in the number-field or nonarchimedean local-field setting. In a finite-dimensional nondegenerate Hermitian E-space V, a Hermitian lattice is a finitely generated O_E-submodule Λ spanning V, and its Hermitian dual is {x∈V : h(x,Λ)⊆O_E}. Integrality means Λ⊆Λ∨ and self-duality means equality; duals formed using a trace or an additive character require those extra choices.

Built on: Unitary group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [HermitianFormsAndLattices §4.0a Duality under projection and intersection](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (wider); [HermitianFormsAndLattices §Lattices.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/HermitianFormsAndLattices) (wider).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 7 papers (checked and corrected):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Hermitian lattice (local integral lattices in Hermitian spaces, their duals and the self-dual condition)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Dual hermitian lattice (hermitian dual L-sharp); Integral hermitian lattice (integrality L contained in L-sharp)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Hermitian dual lattice (trace-dual and additive-character-dual lattices, with inverse different/conductor retained)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Hermitian lattice (arbitrary full O_F lattice in a hermitian space; integrality not assumed); Dual lattice (hermitian dual L^∨={x:h(x,L)⊂O_F})
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Hermitian lattice (projective O_K-lattices, perfect at p)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Hermitian dual lattice (hermitian dual L^∨={x:h(x,L)⊂O_F} for unramified F/F0 and self-duality L=L^∨ (distinct from the F0-linear dual of L0))
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Hermitian lattice (finite locally free O_F-modules with Hermitian pairing, global imaginary quadratic O_F and local quadratic étale O_F; sublattices of any rank)

### Isotropic flag variety

Also: Isotropic Grassmannian.  
For a vector space or locally free module with a nondegenerate bilinear or sesquilinear form, the isotropic flag variety represents flags of locally direct-summand subspaces of prescribed ranks on which the form vanishes. Extra endomorphism actions impose stable-subspace and rank conditions; a single rank gives an isotropic Grassmannian.

Built on: Skew-Hermitian form.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ShimuraData §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (narrower); [MordellLawrenceVenkatesh §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower); [MordellLawrenceVenkatesh §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkatesh) (narrower); [SchubertGeometry §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchubertGeometry) (narrower); [GeometricSatakeAndFusionPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusionPartII) (narrower).  
Status of the work: planned for ShimuraData, after §3.8.  
Needed by 7 papers (checked):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Isotropic flag variety (maximal isotropic F-stable subspaces with PEL ranks)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Flag variety (ordinary complete flags for products of GL_n)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Flag variety (G/P_mu for a reductive group, with specified parabolic and adic analytification)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Flag variety (ordinary partial flags for GL_(d+1), with compact topology on K-points)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Flag variety (General parabolic quotient P\G; Lagrangian two-planes for GSp4)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as Flag variety (full flag G/B for an arbitrary connected reductive group)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Lagrangian Grassmannian (Lagrangian Grassmannian of a symplectic rank-2g space)

### L-packet

Also: Local L-packet.  
An L-packet for a reductive local group G and an admissible parameter phi is the fiber over phi of a specified local Langlands parameter assignment on irreducible admissible representations of G(F). With inner forms included, one retains the group or inner-twist label of each representation and the relevance condition on phi; refinements may label the fiber by representations of a parameter component group.

Built on: Local Langlands parameter; Admissible representation; Inner form; Parameter centralizer.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ModularityAndLanglandsExtensions §3.13](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularityAndLanglandsExtensions) (narrower); [AutomorphicSpectralTheory §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §11.0d, 11.0g, 11.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower).  
Status of the work: in the new roadmap LanglandsParametersAndPacketsDictionary ([pull request #6318](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6318), open).  
Needed by 7 papers (checked):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as L-packet (packets on a reductive p-adic group and its basic inner form)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Discrete series L-packet (real discrete-series packet for U(p,q), with sign labels selecting the prescribed member)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as L-packet (general)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Local L-packet (general)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as L-packet (real tempered packets on a specified inner form)
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as L-packet (cuspidal members of classical packets; even-orthogonal outer-conjugacy convention)
- [Hiraku Atobe, Masao Oi, Seidai Yasuda, *Local newforms for generic representations of unramified odd unitary groups and the Fundamental Lemma*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0057): as L-packet (tempered packets Π_φ of U_{2n+1}(F), with a unique generic member)

### Metaplectic group

Over a local field of characteristic different from two, the metaplectic group is the canonical central double cover of a symplectic group used to linearize the oscillator representation. For Sp₂(R)=SL₂(R), elements can be written (γ,φ) with φ holomorphic and φ(τ)²=cτ+d, with multiplication by composition of automorphy factors; the adelic cover splits over rational symplectic points.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [MetaplecticAutomorphicForms §2.4b](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (same); [MetaplecticAutomorphicForms §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (wider); [MetaplecticAutomorphicForms §2.8a Classical square-root model of the real rank-one cover](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower).  
Status of the work: defined in MetaplecticAutomorphicForms §2.4b.  
Needed by 7 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Metaplectic group (double cover of SL₂(R), integral inverse image and adelic rational splitting)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Metaplectic group (inverse image Mp_2(Z) in the real cover, with holomorphic square-root factors)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Metaplectic group (adelic central circle extension obtained from the metaplectic cocycle, split on rational points)
- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Metaplectic group (general)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Metaplectic group (general)
- [Zhengyu Mao, Chen Wan, Lei Zhang, *Relative Langlands duality for some strongly tempered spherical varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-3): as Metaplectic group (double cover and pullbacks with specified splittings)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Metaplectic group (twofold cover of SL₂, with square-root automorphy factors at the real place)

### Néron–Tate height

Also: Canonical height; Canonical quadratic height.  
For a symmetric line bundle L on an abelian variety over a global field, its canonical height is ĥ_L(x)=lim_n m^{−2n}h_L([m^n]x) for any integer |m|>1 and compatible Weil height. The limit is quadratic and independent of the chosen Weil height; its associated bilinear pairing is (ĥ_L(x+y)−ĥ_L(x)−ĥ_L(y))/2.

Built on: Symmetric twice-theta line bundle; Weil height for a line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [HeightsRationalPointsAndObstructions §0.19](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructions) (wider); [ArakelovGeometryAndAbelianHeightsPartII §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArakelovGeometryAndAbelianHeightsPartII) (wider).  
Status of the work: defined in HeightsRationalPointsAndObstructions §0.19.  
Needed by 7 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Néron–Tate height on a Jacobian (Jacobian height equal to half the twice-theta height)
- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Néron–Tate height (fiberwise canonical height for a specified symmetric ample embedding line bundle; no extra normalization by a)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Néron–Tate height (symmetric ample symmetrization, limit along multiplication by 2)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Néron–Tate height (symmetric ample line bundle over a number field or geometric function field); Fiberwise Néron–Tate height (fiberwise evaluation on an abelian scheme); Moriwaki canonical height (Moriwaki canonical height over a polarized finitely generated field, also fiberwise)
- [Benedict H. Gross and Don B. Zagier, *Heegner points and derivatives of L-series*, Inventiones mathematicae 84 (1986), 225–320](https://wstein.org/papers/bib/Gross-Zagier_Heegner_points_and_derivatives_of_Lseries.pdf): as Néron–Tate height pairing (Jacobian bilinear pairing normalized relative to H and its complex Hermitian extension)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Néron–Tate height (ample symmetric line bundle over Qbar; O_E(O) gives half the x-height)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Canonical height (point heights over polarized geometric function fields via lim h([n]x)/n²)

### Parabolic modulus character

Also: Modulus character; Modular character of a parabolic; δ_P; Modulus of a parabolic subgroup; Modular function.  
For a parabolic P=MU over a local field, its parabolic modulus is δ_P(m)=|det(Ad(m)|Lie U)|. It describes the change of Haar measure on U under conjugation and enters normalized induction as δ_P^{1/2}.

Built on: Levi quotient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (narrower); [AutomorphicFormsOnReductiveGroups §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (narrower); [AdelicAlgebraicGroups §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower).  
Status of the work: planned for HeckeStacksAndLocalShtukas, after §HS4.6.  
Needed by 7 papers (checked):

- [Yuanqing Cai, Solomon Friedberg, Eyal Kaplan, *Doubling constructions: Global functoriality for non-generic cuspidal representations*, Annals of Mathematics 200 (2024), no. 3](https://doi.org/10.4007/annals.2024.200.3.2): as Modulus character (local classical-group parabolics)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Modulus character (absolute determinant of conjugation on the unipotent radical)
- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Modular character of a Borel subgroup (Borel modulus reduced to the coefficient field)
- [Jessica Fintzen, *Types for tame p-adic groups*, Annals of Mathematics 193 (2021), no. 1](https://annals.math.princeton.edu/2021/193-1/p04): as Modulus character (nonarchimedean reductive groups)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Modulus character (δ_P=|ξ_P| with square root fixed by √q; sheaf version on Bun_{M^ab})
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Modulus character (adelic δ_P(p)=|det Ad(p)|Lie U|_A on P(A); algebraic character 2ρ_P; normalized A_P-action)
- [Jean-François Dat, David Helm, Robert Kurinczuk, Gilbert Moss, *Finiteness for Hecke algebras of 𝑝-adic groups*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1034): as Modulus character (δ_P on P=MU, valued in Z[1/p]^×, used to twist M-actions)

### Proper pushforward of algebraic cycles

Also: Proper pushforward of cycles.  
For a proper map f and an integral cycle Z, put f_*[Z]=0 if dim f(Z)<dim Z, and otherwise put f_*[Z]=deg(Z/f(Z))[f(Z)], extending linearly. For schemes this degree is the generic function-field degree; for Deligne–Mumford stacks with rational coefficients it includes the generic stabilizer ratio, so a point has degree [k(x):k]/|Aut(x)|. The operation descends to Chow groups.

Built on: Algebraic cycle; Chow group; Deligne–Mumford stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [VirtualFundamentalClassPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (same); [VirtualFundamentalClassPartII §5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [VirtualFundamentalClassPartII §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower); [VirtualFundamentalClassPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Status of the work: defined in VirtualFundamentalClassPartII §4.1.  
Needed by 7 papers (checked):

- [Vivek Shende and Jacob Tsimerman, *Equidistribution in Bun_2(P^1)*, Duke Mathematical Journal (2017)](https://www.math.toronto.edu/jacobt/): as Pushforward of a divisor (finite maps of smooth curves: divisor pushforward with residue degrees)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Proper pushforward of algebraic cycles (rational cycles on DM stacks, including generic stabilizer weights)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Proper pushforward of cycles (Proper maps of Deligne–Mumford stacks, rational generic stabilizer degree, and proper-support cycles)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Proper pushforward of zero-cycles (proper pushforward on CH_0)
- [Yonatan Harpaz and Olivier Wittenberg, *Zéro-cycles sur les espaces homogènes et problème de Galois inverse*, Journal of the American Mathematical Society (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Norm on a Chow group (finite-extension norm on CH_0; complex-to-real norm at infinity)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Proper pushforward of cycles (proper maps of stacks, stabilizer-weighted degrees)
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Proper pushforward of cycles (proper morphisms of finite-type schemes over a field)

### Rapoport–Zink space

Fix a p-divisible framing object over a residue field, endomorphism/polarization or crystalline-tensor data, and an allowed Hodge type. The Rapoport–Zink functor on schemes with locally nilpotent uniformizer assigns isomorphism classes of deformations with those structures and a structure-compatible quasi-isogeny from their closed-fiber restriction to the framing object; its representing formal moduli space, when it exists, is the Rapoport–Zink space. The base reflex ring, height or similitude restriction, signature and any additional integral conditions are part of the moduli datum, and strict O-modules use relative duality.

Built on: p-divisible group; Quasi-isogeny; Adic formal scheme; Local Shimura datum; Crystalline Tate tensor; Relative Cartier dual.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PELModuliPartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [IgusaVarietiesAndTorsionConcentration §0.27](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/IgusaVarietiesAndTorsionConcentration) (narrower); [PELModuliPartII §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [HilbertModularVarietiesAndShimuraCurves §R18.5.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HilbertModularVarietiesAndShimuraCurves) (narrower); [PELModuliPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [PELModuliPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [PELModuliPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower); [PELModuliPartII §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuliPartII) (narrower).  
Status of the work: planned for ShimuraVarietiesPartII, after §4.8.  
Needed by 7 papers (checked):

- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Relative Rapoport–Zink space (relative ramified unitary exotic moduli with height-zero polarized framing)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Rapoport–Zink space (Hodge-type GSpin moduli with crystalline Tate tensors)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Unitary Rapoport–Zink space (unramified unitary signature (1,n−1), principal relative polarization)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Rapoport–Zink space (unpolarized p-divisible groups framed over an algebraically closed field); Drinfeld formal moduli space (Drinfeld special formal O_D-module datum, including height-zero component)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Unitary Rapoport–Zink space (Unitary signature (n-1,1), principal quasi-polarization, height-2n dimension-n groups and height-zero framing)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Rapoport–Zink space (relative unitary RZ space N_n^{[t]} over Spf O_F̆: basic O_F-triples with height-zero polarized framing quasi-isogeny, vertex-lattice type t)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Unitary Rapoport–Zink space (unitary RZ space N(n−1,1) with ◦-polarized framing, wedge and spin conditions in the ramified case, and N(1,0))

### Semistable scheme

A semistable scheme over a discrete valuation ring R is a flat scheme which étale-locally admits a chart étale over R[t₁,…,t_n]/(t₁⋯t_r−π), where π is a uniformizer; its reduced special fiber has normal crossings. Formal semistability uses completed charts, and the logarithmic special fiber uses t₁⋯t_r=0 with the chart N→N^r over the standard log point; base changes carry the pulled-back log structure.

Built on: Adic formal scheme; Log structure.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ToroidalSemistableReduction §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ToroidalSemistableReduction) (same); [ClassicalAdicEtaleCohomology §4.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [CrystallineCohomology §CR.5:log-algebra.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower); [ProetaleCohomologyOfPAdicCurvesAndTowers §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ProetaleCohomologyOfPAdicCurvesAndTowers) (narrower); [CohomologyComparisonsPartII §4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CohomologyComparisonsPartII) (narrower).  
Status of the work: planned for ToroidalSemistableReduction, after §5.1.  
Needed by 7 papers (checked):

- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Semistable scheme (regular scheme over a Dedekind base, semistable only at p)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Semistable formal scheme (formal schemes over a DVR and their geometric base changes); Semistable log scheme (logarithmic special fibers over standard or valuation log points)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Semistable weak formal scheme (Zariski-local weak formal charts with product of coordinates equal to a uniformizer)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Semistable formal scheme (p-adic formal charts, followed by completed base change to O_C)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Semistable reduction (formal or algebraic semistable pairs, with horizontal boundary and product equal to varpi^h)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Semistable reduction (formal or algebraic semistable pairs, with horizontal boundary and product equal to varpi^h)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Strictly semistable reduction (strictly semistable formal schemes over O_F̆: locally formally smooth over Spf O[[x_1,…,x_r]]/(x_1⋯x_s−π))

### Smooth nonarchimedean analytic morphism

A morphism of nonarchimedean analytic spaces is smooth if locally on source and target it factors as an étale map to a relative analytic polydisc followed by projection. For locally finite-type rigid or analytic adic spaces this is the usual smoothness notion; the relative dimension may vary between components.

Built on: Rigid analytic space; Étale analytic morphism.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AdicEtaleGeometry §A2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (same); [AdicSpacesPartII §R1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower); [AdicSpacesPartIV §F1.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (narrower).  
Status of the work: defined in AdicEtaleGeometry §A2.4.  
Needed by 7 papers (checked):

- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Smooth adic morphism (analytic adic spaces locally of finite type)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Smooth rigid analytic morphism (rigid analytic varieties)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Smooth analytic morphism (rigid and dagger smoothness via relative polydisc charts)
- [Ben Heuer, *A p-adic Simpson correspondence for smooth proper rigid varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Smooth morphism (rigid analytic spaces over K)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Smooth analytic morphism (rigid/adic spaces and overconvergent dagger charts)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Smooth morphism of rigid analytic spaces (relative rigid analytic polydisc charts)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Smooth morphism of analytic adic spaces (analytic adic spaces locally étale over relative unit polydiscs)

### Stable lattice

Also: Invariant lattice; G-stable lattice.  
For a finite-dimensional representation V over the fraction field E of a discrete valuation ring O_E, a stable lattice is a finite free O_E-submodule L spanning V over E and preserved by the group action. Reduction L/m_E L is an actual residual representation; different stable lattices can have different extension classes even when their semisimplifications agree.

Built on: Galois representation; Residual representation.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (one reading). Places: [EtaleCohomologyFoundations §F.4.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ArithmeticGaloisRepresentations §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [ModularCharactersAndBlocks §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ModularCharactersAndBlocks) (narrower); [GaloisRepresentationsOfUnitaryEigenforms §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShortGRH/GaloisRepresentationsOfUnitaryEigenforms) (narrower).  
Needed by 7 papers (checked):

- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as Stable lattice (integral lattice in a continuous p-adic Galois representation)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as Stable lattice (integral lattice in a continuous p-adic Galois representation)
- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Invariant lattice (lattices over finite p-adic extensions and extension to O_(Q̄_p))
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Invariant lattice (p-adic Galois representations)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Factorisation de la cohomologie étale p-adique de la tour de Drinfeld*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Stable lattice (stable lattices in finite-dimensional, Banach and integral-family representations)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Invariant lattice (open bounded group-stable O_L-lattices)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Lattice with prescribed cosocle (stable lattices with specified simple cosocle in residually multiplicity-free irreducibles)

### Tube

Also: Tube of a subscheme.  
For an admissible formal scheme P over a complete discretely valued field, the classical rigid tube of a locally closed special-fibre subset Y is sp^{-1}(Y), with its admissible-open rigid structure. For the adic generic fibre with continuous specialization lambda, define the tube of a closed Z as the interior of lambda^{-1}(Z), and for Y=U∩Z with U open use lambda^{-1}(U) intersected with that tube. Logarithmic and dagger variants retain their specified ambient log or dagger structures; a frame consists of an open immersion X into Xbar and a closed immersion Xbar into P.

Built on: Adic formal scheme; Adic generic fiber; Rigid analytic space.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdicSpacesPartIII §R2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower); [DiamondsAndVStacksPartII §D11.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacksPartII) (narrower); [AdicSpacesPartIV §F1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (narrower); [CrystallineCohomology §CR.6.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (narrower).  
Status of the work: defined in DiamondsAndVStacksPartII §D11.5.  
Needed by 7 papers (checked and corrected):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Tube (locally closed subschemes in smooth frames)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Tube (including log frames)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Tube (inverse image of a locally closed special-fiber subset; weak formal/dagger variant included)
- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Tube (inverse image of a locally closed special-fiber subset; weak formal/dagger variant included)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Tube (specialization tubes in a rigid generic fiber)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Tube (general)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Tubular neighborhood in a prekimberlite (v-sheaf version: tubular neighbourhood X^an ∩ sp^{-1}(S) in a prekimberlite)

### Untilt of a perfectoid space

Also: Untilting.  
For a characteristic-p perfectoid space S, an untilt over a chosen nonarchimedean base E is a perfectoid E-space Ssharp together with an isomorphism (Ssharp)^flat to S, where the tilt is formed affinoid locally and glued. Isomorphisms of untilts must respect this identification; quotienting by Frobenius gives a further equivalence relation only when explicitly requested.

Built on: Perfectoid space; Tilt of a perfectoid field.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DiamondsAndVStacks §D6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same); [PerfectoidSpaces §P1.22](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Status of the work: defined in DiamondsAndVStacks §D6.1.  
Needed by 7 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Untilting (perfectoid F_q-base and untilts over the local coefficient field E)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Tilt and untilt (mixed-characteristic untilt over F and its characteristic-p tilt)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Tilting (geometric tilting and untilting of perfectoid spaces)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Untilting (untilt over the local reflex field)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Untilting (general)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Untilting (untilts over the p-adic base O, including the integral data R♯+)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Untilt (untilts over F; maps S→Spd F)

### v-topology

On perfectoid spaces, a family of morphisms Y_i to X is a v-cover if every quasi-compact open U in X is covered by the images of finitely many quasi-compact opens in the Y_i. The Grothendieck topology generated by these families is the v-topology; the characteristic and base are fixed in the site.

Built on: Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [DiamondsAndVStacks §D2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Status of the work: defined in DiamondsAndVStacks §D2.2.  
Needed by 7 papers (checked):

- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as v-topology (perfectoid spaces over F_q)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as v-topology (characteristic-p perfectoid spaces)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as v-topology (characteristic-p perfectoid spaces)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as v-topology (characteristic-p perfectoid spaces and slice sites)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as v-topology (characteristic-p perfectoid spaces)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as v-topology (characteristic-p perfectoid spaces)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as v-topology (general, on Perf)

### Weyl group of a reductive group

Also: Weyl group; Absolute Weyl group; Longest Weyl element.  
For a maximal torus T of a connected reductive group G, the absolute Weyl group is N_G(T)(k̄)/T(k̄), acting on the geometric character and cocharacter lattices; it is the finite group generated by the root reflections. A choice of positive roots determines the unique longest element sending all positive roots to negative roots. For a maximal k-split torus S, the relative Weyl group is N_G(S)(k)/Z_G(S)(k), rather than N_G(S)(k)/S(k).

Built on: Maximal torus; Abstract root datum of a reductive group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ReductiveGroups §Layer 7: structure theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroups) (same); [ChevalleyGroups §3.3 The Weyl group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ChevalleyGroups) (narrower); [FiniteReductiveGroups §Rational objects.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/FiniteReductiveGroups) (narrower); [LieGroups §6.7 The Weyl group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/LieGroups) (narrower); [KacMoody §2.1 Simple reflections and the Weyl group as a Coxeter group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KacMoody) (narrower); [ReductiveGroupsPartII §RG2.4.1 the Iwahori–Weyl group](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Needed by 7 papers (checked and corrected):

- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Weyl group (absolute Weyl group N_H(T)/T acting on X_*(T); longest element w_0)
- [Olivier Brunat, Olivier Dudas, Jay Taylor, *Unitriangular shape of decomposition matrices of unipotent blocks*, Annals of Mathematics 192 (2020), no. 2](https://doi.org/10.4007/annals.2020.192.2.7): as Weyl group (geometric Weyl group with Frobenius action)
- [Dougal Davis, Lucas Mason-Brown, *The fundamental parallelepiped conjecture for real reductive groups*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2025-0088): as Weyl group (W=N_G(T)/T of a complex reductive group, acting on the abstract Cartan H, h^* and X^*(H))
- [Tobias Barthel, Natàlia Castellana, Drew Heard, Niko Naumann, Luca Pol, *Quillen stratification in equivariant homotopy theory*, Inventiones mathematicae 239 (2025), no. 1](https://doi.org/10.1007/s00222-024-01301-0): as Weyl group of a subgroup (W_G(H)=N_G(H)/H for a subgroup H of a finite group)
- [Paul Balmer, Martin Gallauer, *The geometry of permutation modules*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01350-z): as Weyl group (W_G(H)=N_G(H)/H for a subgroup H of a finite group)
- [Roger Casals, Eugene Gorsky, Mikhail Gorsky, Ian Le, Linhui Shen, José Simental, *Cluster structures on braid varieties*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1048): as Weyl group of an algebraic group (W = N_G(T)/T of a complex simple group as a Coxeter group with simple reflections s_i fixed by B ⊇ T; lifts of w to N_G(T))
- [Andrea Appel, Valerio Toledano Laredo, *Monodromy of the Casimir connection of a symmetrisable Kac–Moody algebra*, Inventiones mathematicae 236 (2024), no. 2](https://doi.org/10.1007/s00222-024-01242-8): as Weyl group of a Kac–Moody algebra (Weyl group of a Kac–Moody algebra: the Coxeter group generated by simple reflections on h*, possibly infinite)

### Étale cycle class map

Also: Etale cycle class.  
For a smooth variety X and ℓ invertible on its base, the étale cycle class map sends a codimension-r algebraic cycle to its degree-2r étale cohomology class with twist r, using the local purity/Gysin fundamental class of each integral component. These classes descend through rational equivalence to CH^r(X), and continuous ℓ-adic and rational maps are obtained by compatible passage through finite coefficients.

Built on: Étale cohomology of an adic space; Étale Tate twist.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleDualityAndPerverseSheaves §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [EtaleCohomologyFoundations §0.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Status of the work: planned for EtaleDualityAndPerverseSheaves, after §1.3.  
Needed by 7 papers (checked):

- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Etale cycle class (absolute p-adic cycle class before Hochschild–Serre projection)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Cohomological cycle class (codimension-r cycle classes, arithmetic and geometric ℓ-adic, supported and de Rham realizations)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Cycle class map (codimension-r cycle classes, arithmetic and geometric ℓ-adic, supported and de Rham realizations)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p02): as Étale cycle class (proper cycles on smooth DM stacks giving compactly supported classes)
- [Zhiwei Yun, Wei Zhang, *Shtukas and the Taylor expansion of L-functions (II)*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p02): as Étale cycle class (Proper r-cycles on smooth 2r-dimensional Deligne–Mumford stacks, valued in H_c^(2r)(-,Qellbar(r)))
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as ℓ-adic cycle class map (Borel–Moore cycle class of i-cycles on possibly singular stacks in H^BM_{2i}(−i))
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Cycle class map to l-adic etale cohomology (smooth X: CH_r(X)⊗Z_ℓ→H^{2d−2r}(X,Z_ℓ(d−r)), and mod ℓ^n version for CH_0)

### Adelic quotient

Also: Automorphic quotient.  
For an algebraic group G over a global field F, its automorphic adelic quotient is G(F)\G(A_F), with the quotient topology. When G(F) is discrete and the quotient admits an invariant measure, use the quotient of Haar measure by counting measure; quotients by a specified central subgroup or restrictions to the kernel of rational absolute-value characters must be stated separately.

Built on: Adelic point group.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdelicAlgebraicGroups §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [AdelicAlgebraicGroups §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicAlgebraicGroups) (narrower); [AutomorphicSpectralTheoryPartII §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheoryPartII) (narrower).  
Status of the work: being added to FunctionFieldArithmetic (§6.10) in [pull request #6292](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6292) (open).  
Needed by 6 papers (checked):

- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Adelic quotient (automorphic and split-center-reduced quotients)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as Adelic homogeneous space (Q-groups and additional compact-level quotients)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Adelic quotient (number-field groups, including quotients with split central directions removed)
- [Ilya Khayutin, Paul D. Nelson, Raphael S. Steiner, *Theta functions, fourth moments of eigenforms and the sup-norm problem II*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.9): as Adelic quotient ([G]=G(Q)\G(A) for G=PB^×, with invariant probability measure)
- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Adelic automorphic quotient (GL_n(Q)\GL_n(A)^1 with invariant probability (Tamagawa) measure and its L^2 space)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Automorphic quotient (X=G(F)\G(A) and the parabolic quotients X_P=U_P(A)M_P(F)\G(A))

### Almost simple algebraic group

Also: Almost k-simple group; Simple algebraic group; k-simple algebraic group.  
A connected semisimple k-group is almost k-simple if it is nontrivial and has no nontrivial proper connected normal k-subgroup of positive dimension. This permits finite central normal subgroups; absolute almost simplicity asks for the same condition after algebraic closure, and an adjoint almost simple group is often called simple.

Built on: Semisimple group scheme.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings). Places: [ReductiveGroupsPartII §RG2.4.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower); [RealSemisimpleLieGroups §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSemisimpleLieGroups) (narrower).  
Status of the work: planned for ReductiveGroups, after §6.1.  
Needed by 6 papers (checked):

- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Almost simple algebraic group (Q-simple adjoint factors in a Shimura datum)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Simple algebraic group (Q-simple factors; not necessarily absolutely simple)
- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Simple algebraic group (F-simple semisimple groups; finite central normal subgroups allowed)
- [Pol van Hoften, appendix by Rong Zhou, *Mod p points on Shimura varieties of parahoric level*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Simple algebraic group (Q-simple adjoint group; absolute simplicity not required)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical \(\ell \)-adic local systems on adjoint Shimura varieties*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01357-6): as Simple algebraic group (Q-simple adjoint group (not absolute simplicity))
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Linear algebraic group over Q (Q-simple (almost Q-simple) derived subgroup of a Mumford–Tate group, inside linear algebraic groups over Q)

### Coarse moduli space of curves

The coarse moduli space M_g assigns to each smooth proper genus-g family a classifying morphism, naturally in base change, and gives a bijection between its geometric points and geometric isomorphism classes of curves. It is universal for such natural maps to algebraic spaces; in the standard curve setting it is a scheme.

Built on: Smooth projective relative curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [PELModuli §M6.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PELModuli) (narrower); [ModularCurves §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ModularCurves) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §1.23.  
Needed by 6 papers (checked):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Coarse moduli scheme of smooth genus-g curves (smooth geometrically connected curves of fixed genus)
- [William Y. Chen, *Nonabelian level structures, Nielsen equivalence, and Markoff triples*, Annals of Mathematics 199 (2024), no. 1](https://annals.math.princeton.edu/2024/199-1/p05): as Coarse moduli space (coarse algebraic spaces for general algebraic stacks, including admissible-cover stacks)
- [Vesselin Dimitrov, Ziyang Gao, Philipp Habegger, *Uniformity in Mordell–Lang for curves*, Annals of Mathematics 194 (2021), no. 1](https://annals.math.princeton.edu/2021/194-1/p04): as Coarse moduli space (coarse moduli of principally polarized abelian varieties)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Coarse moduli space (Coarse moduli of elliptic curves with cyclic subgroup; general stack universal property)
- [Jacob Tsimerman, *The André-Oort conjecture for A_g*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p02): as Coarse moduli space (coarse space of polarized abelian varieties of fixed dimension and polarization type)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Coarse moduli space (coarse moduli space of the functor of principally polarized abelian schemes (A_g), bijective on geometric points)

### Cotangent complex

For a ring homomorphism A→B, the cotangent complex L_(B/A) is obtained from a simplicial polynomial A-algebra resolution P_•→B by forming Ω¹_(P_•/A)⊗_(P_•)B and passing to the associated complex. It is well defined in D(B), lies in nonpositive cohomological degrees for ordinary rings, and extends by the same derived construction to animated rings.

Built on: Kähler differential.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [EnhancedDerivedSheaves §E5:cotangent-export.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [DerivedModuleAlgebra §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra); [VirtualFundamentalClass §3.3 Relative cotangent complexes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass).  
Status of the work: defined in EnhancedDerivedSheaves §E5:cotangent-export.1.  
Needed by 6 papers (checked):

- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Cotangent complex (commutative rings)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Cotangent complex (commutative and animated rings)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Cotangent complex (relative derived differentials and Tor amplitude)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Cotangent complex (ordinary commutative algebras with nonpositive cohomological grading)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Cotangent complex (lci two-term complex in degrees -1 and 0)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Cotangent complex (cotangent complex of a Deligne–Mumford stack, truncation in degrees [−1,0])

### Degree of a zero-dimensional Deligne–Mumford stack

Also: Stack degree.  
For a proper zero-dimensional Deligne–Mumford stack over a field, its degree is the sum of residual-field degrees times local lengths divided by the orders of the geometric stabilizers. For a reduced stack over an algebraically closed field this is Σ_[x]1/|Aut(x)|; base-change or summation over embeddings must be specified separately.

Built on: Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [ComplexMultiplicationAndExplicitReciprocityPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexMultiplicationAndExplicitReciprocityPartII) (narrower).  
Status of the work: planned for VirtualFundamentalClass, after §2.1.  
Needed by 6 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Stack degree (geometric degree at one fixed complex embedding)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Degree of a zero-cycle (degree of a zero-cycle on a proper scheme; trivial stabilizers)
- [Ziyang Gao, Tangli Ge, Lars Kühne, *The Uniform Mordell–Lang Conjecture*, Publications Mathématiques de l'IHÉS (2026)](https://pmihes.centre-mersenne.org/volume/PMIHES_2026__143_/): as Degree of a zero-cycle (linear degree map on CH_0 of a proper variety, with trivial stabilizers)
- [Yonatan Harpaz and Olivier Wittenberg, *On the fibration method for zero-cycles and rational points*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p05): as Degree of a zero-cycle (degree of an integral zero-cycle on a proper variety, extended linearly)
- [Zhiyu Tian, *Local-global principle and integral Tate conjecture for certain varieties*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1054): as Degree of a zero-cycle (degree of zero-cycles on proper schemes over a field (pushforward to Spec k))
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Euler-characteristic degree on K'_0 (Euler-characteristic degree deg_k on gr^n K'_0 (dimension-zero classes) of stacks proper over a field, stabilizer-weighted)

### Eisenstein series

For a rational parabolic P=MN, a section f_lambda of normalized parabolic induction from automorphic data on M defines E(g,f,lambda)=sum_(gamma in P(F)\G(F)) f_lambda(gamma g) where the sum converges. For cuspidal inducing data use its meromorphic continuation in the spectral parameter, evaluating only at regular parameters unless a residue or finite part is specified.

Built on: Normalized parabolic induction; Harish-Chandra map; Cuspidal automorphic representation.  
Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it. Places: [AutomorphicSpectralTheory §1.2 Eisenstein series in the convergence chamber](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AutomorphicSpectralTheory §2.4 Langlands meromorphic continuation and functional equations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicSpectralTheory) (narrower); [AutomorphicLFunctionsAndLocalFactorsPartII §1.3 degenerate Siegel Eisenstein continuation](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactorsPartII) (narrower).  
Needed by 6 papers (checked):

- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Eisenstein series (cuspidal unitary-group sections at regular spectral parameters)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Eisenstein series (normalized induced cuspidal sections)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Eisenstein series (classical group induced from isobaric GL blocks and a cuspidal classical representation)
- [Edgar Assing, Valentin Blomer, *The density conjecture for principal congruence subgroups*, Duke Mathematical Journal 173 (2024), no. 7](https://doi.org/10.1215/00127094-2023-0040): as Eisenstein series (GL_n over Q, induced from the discrete (possibly residual) spectrum of a Levi; meromorphic continuation in λ∈a_{P,C}^* and holomorphy on the unitary axis)
- [Ryan C. Chen, *Co-rank 1 arithmetic Siegel–Weil I: local non-Archimedean*, Inventiones mathematicae 246 (2026), no. 2](https://doi.org/10.1007/s00222-026-01444-2): as Siegel Eisenstein series on U(m,m) (classical normalized Hermitian Siegel Eisenstein series E*(z,s)°_n on U(m,m) of weight n with normalizing factor Λ_m(s)°_n, induced from the Siegel parabolic)
- [Joseph Bernstein, Erez Lapid, *On the meromorphic continuation of Eisenstein series*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1020): as Eisenstein series (induced from arbitrary automorphic forms φ∈A_P with the unnormalized twist φ_λ; number and function fields; series in a sufficiently positive chamber)

### Finite étale torsor

For a finite étale group scheme G over S, a G-torsor T→X is a finite étale surjective morphism with a G-action such that G×_S T→T×_X T, (g,t)↦(gt,t), is an isomorphism. Equivalently it is locally isomorphic to G×_S X in the étale topology.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [AdicEtaleGeometry §A4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §1.15.  
Needed by 6 papers (checked):

- [L. Alexander Betts, Jakob Stix, *Galois sections and p-adic period mappings*, Annals of Mathematics 201 (2025), no. 1](https://doi.org/10.4007/annals.2025.201.1.2): as Finite étale torsor (possibly noncommutative finite groups)
- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Principal homogeneous space (fppf torsors under smooth algebraic groups, including Jacobians)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Etale double cover (constant Z/2-torsor, including split double covers)
- [Stavros Garoufalidis, Peter Scholze, Campbell Wheeler and Don Zagier, *The Habiro ring of a number field*, arXiv:2412.04241](https://arxiv.org/abs/2412.04241): as Kummer torsor (Kummer m-th-root torsor of a unit; fppf variant when m is not invertible)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Principal bundle (algebraic principal G-bundles, locally trivial for the fppf or étale topology)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical \(\ell \)-adic local systems on adjoint Shimura varieties*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01357-6): as Finite étale torsor (torsor under a finite constant group; normal finite levels of the Shimura tower)

### Frobenius conjugacy class

Also: Geometric Frobenius conjugacy class; Frob_v; Frob_x; Frobenius conjugacy class of a representation.  
Fix an arithmetic or geometric Frobenius convention and a coefficient object whose Frobenius at x gives an invertible linear endomorphism of its fiber over the specified coefficient field. Its matrix in a basis has a basis-independent conjugacy class; for a group-valued object use a group-compatible trivialization and record the field over which it exists. For semilinear Frobenius, an iterate gives an ordinary linear conjugacy class only when its coefficient automorphism is trivial; without that condition the appropriate notion is twisted conjugacy.

Built on: Frobenius structure; Group-valued coefficient object.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleCohomologyFoundations §F.0.A2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ShimuraVarietiesPartII §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarietiesPartII) (narrower); [ReductiveGroupsPartII §RG2.0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ReductiveGroupsPartII) (narrower).  
Status of the work: planned for PadicDifferentialEquationsAndRigidCohomology, after §RD.6.2.  
Needed by 6 papers (checked and corrected):

- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Frobenius conjugacy class (ordered product phi(a)phi(a^p)...phi(a^(p^(d-1))) and matching ell-adic convention)
- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Geometric Frobenius conjugacy class (ℓ-adic representations and finite-field points of Shimura models)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Geometric Frobenius (inverse of arithmetic Frobenius; action on inertia invariants)
- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Unramified Frobenius (arithmetic Frobenius automorphism on the completed maximal unramified extension; inverse convention)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Frobenius conjugacy class (Mumford–Tate and Shimura G(Q_l)-local systems)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Frobenius conjugacy class (canonical G(Q_l)-local system and unramified specializations)

### Frobenius module

Given a field K with an endomorphism φ, a Frobenius module is a K-vector space D with a φ-semilinear endomorphism Φ, so Φ(ax)=φ(a)Φ(x). Finite dimension and invertibility are additional conditions; an invertible linearization gives the usual isocrystal version.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PrismaticCohomologyPartIII §6.1 Derived Frobenius fixed points of a φ-module](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartIII) (wider); [PadicDifferentialEquationsAndRigidCohomology §RD.4.17 F-spaces: vector spaces with a semilinear Frobenius](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology).  
Status of the work: defined in PrismaticCohomologyPartIII §6.1.  
Needed by 6 papers (checked):

- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Frobenius module (K₀ or Q_p^nr with possibly noninvertible Frobenius)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Frobenius module over a period ring (finite free B or B+ module with bijective semilinear Frobenius)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Isocrystal (E-isocrystal: finite-dimensional over completed maximal unramified E, bijective q-Frobenius)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Frobenius module (finite locally free phi^a-module over a period ring or period sheaf)
- [Nobuo Tsuzuki, *Minimal slope conjecture of F-isocrystals*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-1): as Frobenius module (finite projective modules over Frobenius lift rings with invertible linearization)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as F-isocrystal (finite-dimensional breve F-space with bijective σ-semilinear Φ; (V⊗breve F, ρ(b)σ) from representations)

### Frobenius polynomial

For a finite-dimensional coefficient fiber with invertible geometric Frobenius Phi_x, define P_x(T)=det(1-T Phi_x). Its local Euler factor is the rational function P_x(T)^(-1), also expandable as a formal power series; the monic characteristic polynomial is det(T-Phi_x)=T^n P_x(T^(-1)). Replacing geometric Frobenius by its arithmetic inverse inverts the eigenvalues.

Built on: Lisse Weil sheaf; Frobenius element.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticGaloisRepresentations §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [ArithmeticGaloisRepresentations §2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [AbelianSchemesAndArithmeticModuli §A6.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AbelianSchemesAndArithmeticModuli) (narrower); [PadicDifferentialEquationsAndRigidCohomology §RD.6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicDifferentialEquationsAndRigidCohomology) (narrower).  
Status of the work: planned for DeligneWeightsAndPurity, after §5.2.  
Needed by 6 papers (checked and corrected):

- [Tomoyuki Abe, *Langlands correspondence for isocrystals and the existence of crystalline companions for curves*, Journal of the American Mathematical Society (2018)](https://www.ams.org/jams/2018-31-04/S0894-0347-2018-00898-7/): as Frobenius polynomial of a Weil sheaf (geometric Frobenius on a Weil-sheaf stalk)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Frobenius characteristic polynomial (det(1-tF), geometric étale Frobenius and compatible crystalline iterates)
- [Michael Lipnowski and Jacob Tsimerman, *How large is A_g(F_q)?*, Duke Mathematical Journal (2018)](https://www.math.toronto.edu/jacobt/): as Frobenius characteristic polynomial (det(T−Frob_q) of the q-power abelian endomorphism on V_ℓ(A), degree 2 dim A)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Frobenius polynomial (Good reduction of an abelian surface; characteristic-zero polynomial at 3 and residual polynomial at 2)
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as Euler factor (Euler polynomial det(1-uFrob) on inertia invariants)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Frobenius eigenvalue multiset (reciprocal-root multiset for Frobenius on H^1 of a curve, paired α_iα_(i+g)=q)

### Hodge realization of cohomology

For a smooth projective complex variety, its degree-j Hodge realization is Betti cohomology equipped with the Hodge filtration obtained from the truncated algebraic de Rham complex under the Betti–de Rham comparison. With coefficients in a polarizable pure variation, use the filtered de Rham complex of its flat bundle and the corresponding Betti local system; the resulting structure has weight j plus the coefficient weight.

Built on: Hodge structure with coefficients; Algebraic de Rham cohomology; Variation of Hodge structure; Cohomology with local coefficients.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexComparisonPartII §C5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexKahlerGeometry §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: planned for ComplexComparisonPartII, after §C5.3.  
Needed by 6 papers (checked):

- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Hodge structure on geometric cohomology (smooth projective cohomology and the specified homogeneous algebraic coefficient local systems)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Geometric Hodge structure (canonical rational Hodge structure on smooth proper/projective complex cohomology)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Betti cohomology (canonical rational Hodge structure on smooth proper/projective complex cohomology)
- [Brian Lawrence, Akshay Venkatesh, *Diophantine problems and p-adic period mappings*, Inventiones mathematicae 221 (2020)](https://arxiv.org/abs/1807.02721): as Geometric Hodge structure (canonical rational Hodge structure on smooth proper/projective complex cohomology)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Hodge structure on the cohomology of a smooth projective variety (pure weight-w Hodge structure on H^w(Y^an,Z)/torsion of a smooth projective complex variety; structures of algebro-geometric origin cut out by correspondences)
- [Ananth N. Shankar, Jacob Tsimerman, *Abelian varieties not isogenous to Jacobians over global fields*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0016): as Hodge structure on first cohomology (weight-one Hodge structure on H^1(A(C),Q) of a complex abelian variety)

### Hodge–Tate period map

For an infinite-p-level Shimura tower equipped with its Hodge–Tate G-filtration, the Hodge–Tate period map is the G(ℚ_p)-equivariant map to the flag variety of the relevant cocharacter type classifying that filtration. In PEL or Hodge-type realizations its value is obtained by transporting the Hodge–Tate filtration through a tensor- and polarization-compatible Tate-module trivialization. Extensions to compactifications require a separate construction.

Built on: Hodge–Tate filtration; Infinite-level modular curve; Isotropic flag variety.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HodgeTateAndCanonicalSubgroups §2.12](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [PerfectoidShimuraVarieties §3.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower); [HodgeTateAndCanonicalSubgroups §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HodgeTateAndCanonicalSubgroups) (narrower); [AutomorphicBundles §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower); [AdmissiblePairsAndPadicHodgeStructures §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdmissiblePairsAndPadicHodgeStructures) (narrower); [PerfectoidShimuraVarieties §6.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidShimuraVarieties) (narrower).  
Status of the work: defined in HodgeTateAndCanonicalSubgroups §2.12.  
Needed by 6 papers (checked and corrected):

- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of non-compact unitary Shimura varieties*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.1): as Hodge–Tate period map (infinite-level PEL Shimura varieties and compactifications)
- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as Hodge–Tate period map (infinite-level modular curve)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Hodge–Tate period map (tensor-compatible Hodge-type Shimura variety)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Hodge–Tate period map (period map from a trivialized etale realization and the trace filtration of a period lattice)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Hodge–Tate period map (Genus-two perfectoid tower and toroidal-boundary extension)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Hodge-Tate period map (toroidal infinite-level Shimura variety, morphism of ringed sites to the adic flag variety defined Tannakianly by Hodge–Tate filtrations of V_ket)

### Hyperelliptic curve

For the chosen-cover convention here, take a smooth proper geometrically integral curve C over k together with a specified finite separable morphism C→P^1_k of degree two; allow genus one as well as the usual hyperelliptic range g≥2. In characteristic different from two, after choosing an affine coordinate on P^1, it has an equation y^2=f(x) with f separable over k, with the smooth proper model understood; squarefreeness alone suffices when k is perfect.

Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [HyperellipticCurves §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HyperellipticCurves) (narrower); [AlgebraicCurves §10.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicCurves) (narrower).  
Status of the work: defined in HyperellipticCurves §0.2.  
Needed by 6 papers (checked and corrected):

- [Manjul Bhargava, Benedict H. Gross, Xiaoheng Wang, appendix by Tim Dokchitser and Vladimir Dokchitser, *A positive proportion of locally soluble hyperelliptic curves over Q have no point over any odd degree extension*, Journal of the American Mathematical Society (2017)](https://collaborate.princeton.edu/en/publications/a-positive-proportion-of-locally-soluble-hyperelliptic-curves-ove/): as Hyperelliptic curve (specified double cover over Q; genus at least one)
- [Manjul Bhargava, *Galois groups of random integer polynomials and van der Waerden's Conjecture*, Annals of Mathematics 201 (2025), no. 2](https://annals.math.princeton.edu/2025/201-2/p01): as Hyperelliptic curve (smooth projective model y²=f(x), irreducible f over Q)
- [Manjul Bhargava, Arul Shankar, Takashi Taniguchi, Frank Thorne, Jacob Tsimerman, Yongqiang Zhao, *Bounds on 2-torsion in class groups of number fields and integral points on elliptic curves*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Hyperelliptic curve (separable f over Q; low-genus degree-two covers allowed)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as Hyperelliptic curve (Squarefree quintic genus-two curve with rational Weierstrass point)
- [Laura DeMarco, Holly Krieger, Hexi Ye, *Uniform Manin-Mumford for a family of genus 2 curves*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p05): as Hyperelliptic curve (genus two in characteristic zero)
- [Vivek Shende and Jacob Tsimerman, *Equidistribution in Bun_2(P^1)*, Duke Mathematical Journal (2017)](https://www.math.toronto.edu/jacobt/): as Hyperelliptic curve (specified separable double cover and its pullback O(1), including low genus)

### Incoherent Eisenstein series

An incoherent quadratic collection and a Schwartz function determine local sections of a degenerate principal series by evaluation at zero in the Weil representations. Their tensor product is extended to a specified standard section Φ(g,s), and E(g,s,Φ)=Σ_(γ∈P(F)\G(F))Φ(γg,s) defines the incoherent Eisenstein series by meromorphic continuation from its convergence region.

Built on: Incoherent quadratic space; Weil representation; Principal series representation.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [MetaplecticAutomorphicForms §6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [MetaplecticAutomorphicForms §6.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MetaplecticAutomorphicForms) (narrower); [GrossZagierAndArithmeticHeightsPartII §13.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeightsPartII) (narrower); [GrossZagierAndArithmeticHeights §6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower); [FunctionFieldArithmetic §7.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctionFieldArithmetic) (narrower).  
Status of the work: defined in MetaplecticAutomorphicForms §6.7.  
Needed by 6 papers (checked):

- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Incoherent Hilbert Eisenstein series (binary totally real Hilbert case, parallel weight one)
- [Jan Hendrik Bruinier, Stephan Ehlen, Tonghai Yang, *CM values of higher automorphic Green functions for orthogonal groups*, Inventiones Mathematicae (2021)](https://link.springer.com/journal/222/volumes-and-issues/225-3): as Incoherent Eisenstein series (negative binary lattice; weight one derivative at s=0)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Higher Siegel–Weil formula for unitary groups: the non-singular terms*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/235-2): as Siegel Eisenstein series (general unramified Siegel Eisenstein series on a unitary group over a function field; no incoherence condition)
- [Qiao He, Chao Li, Yousheng Shi, Tonghai Yang, *A proof of the Kudla–Rapoport conjecture for Krämer models*, Invent. Math. 234 (2023), no. 2, 721–817](https://doi.org/10.1007/s00222-023-01209-1): as Siegel Eisenstein series (unitary Siegel Eisenstein series from coherent or incoherent hermitian data)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Incoherent Siegel Eisenstein series (quadratic Siegel–Weil section, standard meromorphic family and central derivative)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Siegel Eisenstein series (unitary hermitian Siegel–Weil family and its central derivative)

### Ind-scheme

An ind-scheme is a functor represented as a filtered colimit of schemes, with transition maps and the topology or functor category specified. In the strict convention the transition maps are closed immersions, and ind-projective means that such a presentation can be chosen with projective terms.

Tau Ceti roadmaps: two readers disagree on whether the roadmaps cover it (two readings). Places: [FormalConnectionsOpers §3A.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers); [EndoscopicTransferAndUnitaryTraceComparison §3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison); [GeometricSatakeAndFusion §0.31](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion).  
Status of the work: planned for SchemeAndStackFoundations, after §1.4.  
Needed by 6 papers (checked):

- [Mark Kisin, Georgios Pappas, *Integral models of Shimura varieties with parahoric level structure*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Ind-scheme (strict ind-projective affine Grassmannian)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Ind-scheme (closed-immersion system of Schubert-bounded Grassmannian pieces)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Ind-scheme (strict closed-immersion presentation; ind-proper variant)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Ind-scheme (closed-embedding presentations, ind-projective Grassmannians and bounded supports)
- [Daxin Xu, Xinwen Zhu, *Bessel F-isocrystals for reductive groups*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-3): as Ind-scheme (closed-immersion filtered presentations of the affine Grassmannian)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Ind-scheme (strict ind-schemes with perfect projective stages)

### Inner form

Also: Inner twist.  
Fix a separable closure kˢ of k and k-groups G and H. An inner twist is a kˢ-isomorphism ψ:G_{kˢ}→H_{kˢ} for which ψ⁻¹σ(ψ) is inner for every σ∈Gal(kˢ/k); H is an inner form when such a ψ exists, and the marking is retained modulo compatible k-isomorphisms and inner conjugation. For connected reductive G this gives an adjoint-valued descent cocycle, not a chosen G-valued cocycle; over a perfect field one may write k̄ instead of kˢ.

Built on: Reductive group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §1.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [BunGAndNewtonStrata §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/BunGAndNewtonStrata) (narrower).  
Status of the work: planned for ReductiveGroups, after §9D.8.  
Needed by 6 papers (checked and corrected):

- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Inner form (connected reductive group over a p-adic field; GL_m(D) for GL_n)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Inner form (identification with a quasi-split inner form)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Inner form of type A (adjoint inner type A: PGL_m(D), and restriction of scalars)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Inner form (general)
- [Tasho Kaletha, *Rigid inner forms of real and p-adic groups*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p06): as Inner twist (inner twists with their descent isomorphisms)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Inner form (quasi-split inner form with an inner twisting over breve F)

### Intersection number of line bundles

Also: Geometric intersection number.  
For a projective pure d-dimensional scheme X over a specified field k, put χ_k(X,F)=Σ_i(−1)^i dim_k H^i(X,F) and define (L₁⋯L_d)_k as the coefficient of n₁⋯n_d in χ_k(X,⊗_i L_i^{n_i}). It equals Σ_{I⊆{1,…,d}}(−1)^{d−|I|}χ_k(X,⊗_{i∈I}L_i), and extends multilinearly to Pic(X)⊗ℚ; the same definition works for proper k-schemes of dimension d.

Built on: Rational line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [CyclotomicClassGroupsAndStickelberger §4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (same); [DynamicalDegreesOfRationalMaps §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DynamicalDegreesOfRationalMaps) (wider).  
Status of the work: defined in CyclotomicClassGroupsAndStickelberger §4.3.  
Needed by 6 papers (checked and corrected):

- [Xinyi Yuan, *Arithmetic bigness and a uniform Bogomolov-type result*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.2): as Geometric intersection number of line bundles (projective schemes over a field and rational coefficients)
- [Jerson Caro, Hector Pasten, *A Chabauty–Coleman bound for surfaces*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-3): as Intersection number (mixed divisor intersections on surfaces and ambient abelian varieties)
- [Davesh Maulik, Ananth N. Shankar, Yunqing Tang, *Picard ranks of K3 surfaces over function fields and the Hecke orbit conjecture*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-3): as Intersection pairing (two divisor classes on a smooth proper surface)
- [Junyi Xie, Xinyi Yuan, *Geometric Bogomolov conjecture in arbitrary characteristics*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/229-2): as Intersection number (mixed top intersection on a proper integral variety)
- [Ana María Botero, José Ignacio Burgos Gil, David Holmes, Robin de Jong, *Rings of Siegel–Jacobi forms of bounded relative index are not finitely generated*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0059): as Intersection number (real Cartier divisors on a smooth projective d-fold)
- [Niki Myrto Mavraki, Harry Schmidt, *On the dynamical Bogomolov conjecture for families of split rational maps*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0041): as Intersection number (proper r-dimensional varieties (models of r-dimensional generic fibres over a curve): deg(c_1(L_1)⋯c_1(L_r)∩[V]))

### Irreducible representation

A representation is irreducible if its space is nonzero and it has no nonzero proper invariant subobject in the specified representation category. For algebraic or smooth modules these are invariant linear subspaces; for unitary Hilbert representations these are closed invariant subspaces.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SmoothRepresentationsOfLocalGroupsPartII §0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroupsPartII) (narrower); [CompactGroupsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/CompactGroupsPartII) (narrower); [CStarAlgebras §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CStarAlgebras) (narrower); [ClassicalGroups §Exact supplier contracts / From Mathlib](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RepresentationTheory/ClassicalGroups) (narrower).  
Status of the work: planned for AutomorphicFormsOnReductiveGroups, after §3.1.  
Needed by 6 papers (checked):

- [Wee Teck Gan and Atsushi Ichino, *The Shimura–Waldspurger correspondence for Mp_2n*, Annals of Mathematics 188 (2018), no. 3](https://annals.math.princeton.edu/2018/188-3/p05): as Irreducible unitary representation (unitary Hilbert representation, using closed invariant subspaces)
- [Dihua Jiang, Lei Zhang, *Arthur parameters and cuspidal automorphic modules of classical groups*, Annals of Mathematics 191 (2020), no. 3](https://annals.math.princeton.edu/2020/191-3/p02): as Irreducible representation (algebraic, smooth admissible and Hilbert conventions)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Irreducible representation (residual constituents over an algebraically closed field)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Irreducible unitary representation (topological irreducibility of a unitary Hilbert representation)
- [Radu Toma, *The sup-norm problem for newforms of large level on \(\operatorname{PGL}(n)\)*, Inventiones mathematicae 244 (2026), no. 3](https://doi.org/10.1007/s00222-026-01409-5): as Topologically irreducible representation (topological irreducibility of a continuous unitary Hilbert representation (closed invariant subspaces))
- [George Boxer, Frank Calegari, Toby Gee, *Cuspidal cohomology classes for GL_{h}(𝐙)*, Journal of the American Mathematical Society 38 (2025), no. 2](https://doi.org/10.1090/jams/1050): as Irreducible representation (local groups and mixed adelic (g,K_∞)×G(A_f)-modules)

### Jacquet module

Also: Jacquet functor.  
For P=MN and a smooth representation V of a reductive nonarchimedean group, the unnormalized Jacquet module is V_N=V/span{nv-v:n in N,v in V}, with its induced M-action. The normalized Jacquet module is delta_P^(-1/2) tensor V_N, so the two conventions have the same vanishing but different M-actions.

Built on: Smooth representation; Parabolic modulus character.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SmoothRepresentationsOfLocalGroups §SR.2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothRepresentationsOfLocalGroups) (wider).  
Status of the work: defined in SmoothRepresentationsOfLocalGroups §SR.2.2.  
Needed by 6 papers (checked):

- [Colin J. Bushnell and Guy Henniart, *Higher ramification and the local Langlands correspondence*, Annals of Mathematics 185 (2017), no. 3](https://annals.math.princeton.edu/2017/185-3/p05): as Jacquet module (unnormalized GL_n coinvariants used to test supercuspidality)
- [Dan Ciubotaru, Michael Harris, *On the generalized Ramanujan and Arthur conjectures over function fields*, Annals of Mathematics 204 (2026), no. 2](https://annals.math.princeton.edu/2026/204-2/p03): as Jacquet module (normalized Jacquet functor for reductive local groups)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as Jacquet module (unnormalized upper-unipotent coinvariants for GL₂(Q_p))
- [Jaime Lust and Shaun Stevens, *On depth zero L-packets for classical groups*, Proceedings of the London Mathematical Society 121 (2020), 1083–1120](https://arxiv.org/abs/1611.08421): as Jacquet module (unnormalized Jacquet coinvariants and their normalized twist)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Jacquet module (GL₂ upper-unipotent coinvariants; only vanishing is used)
- [Linus Hamann, David Hansen, Peter Scholze, *Geometric Eisenstein series I: finiteness theorems*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01433-5): as Jacquet module (normalized Jacquet module (twist by δ_P^{-1/2}))
