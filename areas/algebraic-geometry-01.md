# Algebraic geometry: definitions 1 to 100 of 1332

Ordered by the number of papers that need the definition. [All areas](README.md) · [searchable version](https://cbirkbeck.github.io/definitions-census/)

### Derived direct and inverse image

Also: Derived pushforward; Derived pullback; Rf_*; Lf^*; Derived direct image; Total direct image; Total derived direct image.  
For a morphism f:X→Y of schemes or stacks (possibly derived), Lf^*:D_qc(Y)→D_qc(X) is the left derived functor of module pullback (derived tensor product with O_X over f^{-1}O_Y) and Rf_*:D_qc(X)→D_qc(Y) the right derived functor of direct image, with Lf^*⊣Rf_*. For proper f between noetherian schemes Rf_* preserves bounded coherent complexes, and Lf^* does when f has finite Tor dimension (e.g. quasi-smooth).

Built on: Derived category of quasi-coherent complexes; Bounded derived category of coherent sheaves; Finite Tor dimension.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [EnhancedDerivedSheaves §E1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (wider).  
Status of the work: planned for QuasicoherentSheavesOnPrestacks, after §5.4.  
Needed by 36 papers (checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Derived pullback and pushforward (on bounded coherent categories, proper p and quasi-smooth q)
- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Derived direct image (Rf_* along projections of smooth projective products, preserving bounded coherent complexes)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Cohomology local system (higher direct image R^n f_*Z of a smooth proper family, a local system with fibres H^n(X_s,Z))
- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Derived pullback (Lf^* along the projections X×Y→X, Y)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Derived pullback (derived pullback Lf^* along flat morphisms, preserving bounded coherent complexes); Derived pushforward (derived pushforward Rf_* along proper morphisms of varieties, giving bounded coherent complexes)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Higher direct image (higher direct images R^iπ_* of W_nO_Y-, WO_Y-modules (Zariski) and of étale Z/p^n-, Z_p-, Q_p-sheaves)
- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Derived direct image (equivariant coherent complexes, Springer and closed-orbit pushforwards)
- [David Ben-Zvi, Harrison Chen, David Helm, David Nadler, *Coherent Springer theory and the categorical Deligne-Langlands correspondence*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01224-2): as Derived pushforward and pullback (derived pushforward on QC/IndCoh of derived stacks, together with derived pullback f^* and f^!)
- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Derived global sections of a sheaf of modules (RΓ(Y,F) in D(R) for schemes Y over Spec R and O_Y-modules F (O_Y, O_Y(−mE), ideal sheaves); Čech computation on blow-ups)
- [Sabin Cautis, Harold Williams, *Canonical bases for Coulomb branches of 4d \(\mathcal{N} =2\) gauge theories*, Inventiones mathematicae 245 (2026), no. 2](https://doi.org/10.1007/s00222-026-01416-6): as Derived pushforward and pullback (∞-categorical f_*, together with pullbacks f^*, f^!, on QCoh/Coh/IndCoh of (ind-)geometric derived stacks; i_* along R→Gr×N_O and σ^* along the zero section)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Derived direct image (coherent and constructible complexes for proper maps of complex varieties)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Derived direct image (Rpi_* of powers of a line bundle for proper flat families; locally perfect and base-change compatible)
- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Higher direct image (higher direct images R^kf_* of abelian sheaves)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Derived direct image (constant rational sheaves along proper maps of varieties and of quotient stacks)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Derived direct image (O-module complexes, including total direct image from an augmented simplicial scheme)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Derived direct image (Rf_* of the relative overconvergent de Rham complex to the base tube, in f^{-1}O- or j^†O-modules)
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Derived direct image (Rf_* for sheaf complexes; for the proper addition map equal to Rf_!)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Direct image of a sheaf (underived direct image of O-modules (i_*O_Y for a closed immersion), equivariant on quotient stacks)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Higher direct image (R^1π_* of the universal r-spin root on the universal twisted curve, a vector bundle when R^0π_*=0 (via base change))
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Higher direct image (R^if_*C for smooth proper maps of complex analytic spaces, a local system with fibres H^i(Y_u,C))
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Derived direct image (Rπ_* of O-module complexes along the universal curve of a moduli stack)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Higher direct image (R^i of pushforward along morphisms of sites ν:Y_v→Y_ét, μ:Y_v→Y_Ét)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived direct image (étale Rj_* for j:X[1/p]→X and its truncations)
- [Anna Cadoret, Chun-Yin Hui, Akio Tamagawa, *Geometric monodromy — semisimplicity and maximality*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p05): as Higher direct image (higher étale direct-image cohomology sheaves for smooth proper morphisms)
- [Ana Caraiani, Peter Scholze, *On the generic part of the cohomology of compact unitary Shimura varieties*, Annals of Mathematics 186 (2017), no. 3](https://annals.math.princeton.edu/2017/186-3/p01): as Derived étale direct image on adic spaces (derived étale pushforward for the Hodge–Tate period map of adic spaces)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived direct image (Rν_*, Rf_* and derived global sections for the specified coefficient sites)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived sheaf cohomology (Rν_*, Rf_* and derived global sections for the specified coefficient sites)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived sheaf cohomology (Rν_*, Rf_* and derived global sections for the specified coefficient sites)
- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Relative p-adic étale cohomology (relative continuous p-adic étale cohomology R^1 f_et* of abelian schemes in characteristic p)
- [Pierre Deligne, *La conjecture de Weil. II*, Publications mathématiques de l'IHÉS 52 (1980), 137–252](https://www.numdam.org/article/PMIHES_1980__52__137_0.pdf): as Direct image of an adic sheaf (degree-zero underived j_* of an adic sheaf, not the full Rj_*)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Higher direct image (formal, adic, crystalline and prismatic morphisms of ringed topoi)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as Derived sheaf cohomology (derived global sections, direct images and their cohomology)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Higher direct image (higher direct-image sheaves on analytic étale/pro-étale sites)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Sheaf cohomology (Ordinary sheaf cohomology of O-modules and structural R^i pi_* on formal schemes; sheaves regarded as degree-zero complexes)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Hypercohomology (hypercohomology H^j(Y,K)=H^jRΓ(Y,K), negative degrees allowed)
- [David Urbanik, *Geometric G-functions and atypicality*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0079): as Higher direct image local system (R^w f^an_* Z and R^w f^an_* Q for a smooth projective family of complex varieties (a local system by Ehresmann), modulo torsion)

### De Rham period ring

Also: Fontaine’s B_dR; de Rham period ring; Fontaine de Rham period ring.  
For a characteristic-zero perfectoid untilt with integral ring R^+, put A_inf=W(R^{+♭}) with its Fontaine map θ, and define B_dR^+=lim_n A_inf[1/p]/(ker θ)^n and B_dR=B_dR^+[1/ξ], locally choosing a generator ξ of ker θ. The filtration is Fil^iB_dR=ξ^iB_dR^+, independent of the generator, and these constructions sheafify on perfectoid test spaces. For a completed algebraic closure of a p-adic field this gives Fontaine’s filtered Galois period field; the relative object need not be a field.

Built on: Tilt of a ring; Perfectoid space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [VectorBundlesAndIsocrystals §Completed local period rings](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals); [AInfCohomology §Rational pro-étale de Rham period sheaves](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AInfCohomology) (narrower); [PadicPeriodRings §3.1 The canonical de Rham completion and its Galois action (with 3.2, 3.3)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings); [PadicHodgeTheory §0.2 Tilt coordinates, the theta ideal and de Rham filtration](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicHodgeTheory) (narrower).  
Status of the work: defined in VectorBundlesAndIsocrystals.  
Needed by 27 papers (checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as De Rham period ring (Fontaine rings for C_p)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as de Rham period ring (untilts and relative period-ring sheaves on perfectoid test bases)
- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as de Rham period ring (p-adic representations and filtered period modules)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as De Rham filtration (ξ-adic filtration, induced crystalline filtration and tensor filtration)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as de Rham period ring (B_dR+ and B_dR with coefficient extensions)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as de Rham period ring (Fontaine B_dR^+ and B_dR with Galois action, filtration and topological structures)
- [Pierre Colmez, Wiesława Nizioł, *Syntomic complexes and p-adic nearby cycles*, Inventiones Mathematicae (2017)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as De Rham period ring (Fontaine B_dR^+ and B_dR with Galois action, filtration and topological structures)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as De Rham period ring (Fontaine B_dR^+ and B_dR with Galois action, filtration and topological structures)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as De Rham period ring (Fontaine B_dR^+ and B_dR with Galois action, filtration and topological structures)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as de Rham period ring at a primitive point (completion at an arbitrary primitive point of the Fargues–Fontaine period space)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as De Rham period ring (B_dR^+ and filtered B_dR over C_p)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as de Rham period ring (relative period rings of affinoid perfectoid untilts)
- [Christophe Breuil, Florian Herzig, Yongquan Hu, Stefano Morra, Benjamin Schraen, *Gelfand–Kirillov dimension and mod p cohomology for GL_2*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as p-adic period ring (Fontaine de Rham and crystalline period rings)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as de Rham period ring (B_dR⁺ and B_dR of a completed algebraic closure, with t-adic filtration)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as de Rham period ring (B_dR⁺ and B_dR of a completed algebraic closure, with t-adic filtration)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as de Rham period ring (B_dR⁺ and B_dR of a completed algebraic closure, with t-adic filtration)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as de Rham period ring (relative perfectoid affinoids and E-coefficients)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as de Rham period ring (B_dR for C_p with its filtration and Galois action)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as de Rham period ring (Fontaine B_dR over C_p)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as De Rham period ring (B_dR with cyclotomic filtration)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as De Rham period ring (Fontaine B_dR with t-adic filtration)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (I)*, Inventiones mathematicae 178 (2009), 485–504](https://www.math.ucla.edu/~shekhar/papers/results.pdf): as de Rham period ring (B_dR-plus and its fraction field)
- [Chandrashekhar Khare and Jean-Pierre Wintenberger, *Serre’s modularity conjecture (II)*, Inventiones mathematicae 178 (2009), 505–586](https://www.math.ucla.edu/~shekhar/papers/proofs.pdf): as de Rham period ring (B_dR-plus and B_dR)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as De Rham period ring (absolute and relative perfectoid coefficients, with filtration and topology)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Filtered de Rham period ring (filtered topological Galois ring and tensor filtration)
- [Peter Scholze and Jared Weinstein, *Berkeley lectures on p-adic geometry*, Annals of Mathematics Studies 207, Princeton University Press (2020)](https://people.mpim-bonn.mpg.de/scholze/Berkeley.pdf): as Relative de Rham period ring (relative perfectoid untilts over Q_p with functorial topologies)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as de Rham period ring (B⁺dR of a perfectoid field K and its quotient B⁺dR/ξ²)

### Derived global sections

Also: Hypercohomology; Sheaf hypercohomology; RΓ.  
For a sheaf of complexes on a site, derived global sections RΓ are the right-derived functor of global sections, computed using an appropriate injective or fibrant resolution. In the enhanced setting RΓ is the homotopy-coherent sections functor and retains the induced algebra structure when the coefficient object has one.

Built on: Derived category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EnhancedDerivedSheaves §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [ClassicalAdicEtaleCohomology §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [DiamondEtaleCohomology §C3.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower); [SchemeAndStackFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EtaleCohomologyFoundations §F.2.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [ArithmeticLocallySymmetricSpaces §ALS.1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticLocallySymmetricSpaces) (narrower).  
Status of the work: planned for EnhancedDerivedSheaves, after §0.4.  
Needed by 27 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Derived global sections (complex and derived-algebra sheaves on sites)
- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Derived global sections (general)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Derived global sections (complexes on stacks computed by simplicial descent)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Sheaf cohomology (cohomology of a sheaf, including proper-support sections); Hypercohomology (hypercohomology of a sheaf complex)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Compactly supported cohomology (rational Betti and finite-monodromy coefficients)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Compactly supported ℓ-adic cohomology (geometric Hitchin fibers and stack descent with Q_lbar coefficients)
- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as Compactly supported cohomology (topological rational and algebraic l-adic compact supports)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Sheaf cohomology (cohomology and hypercohomology on v- and étale sites)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Hypercohomology (hypercohomology of étale complexes)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Hypercohomology (total hypercohomology of bounded-support Satake sheaves, regarded as ungraded)
- [Fabrizio Andreatta, Eyal Z. Goren, Benjamin Howard, Keerthi Madapusi Pera, *Faltings heights of abelian varieties with complex multiplication*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p03): as Hypercohomology (relative algebraic de Rham complex)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived global sections (multiplicative prismatic complexes)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Derived global sections (complexes of sheaves and their derived global sections)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Derived global sections (derived global sections; analogous derived pushforwards are also used)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Hypercohomology (bounded-below complexes on an analytic site)
- [Mark Kisin, Keerthi Madapusi Pera, Sug Woo Shin, *Honda-Tate theory for Shimura varieties*, Duke Mathematical Journal (2022)](https://people.math.harvard.edu/~kisin/preprints.html): as Hypercohomology (hypercohomology of the de Rham complex)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as Hypercohomology (bounded-below complexes of sheaves)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Sheaf hypercohomology (derived sections of sheaves of complexes or spectra)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Hypercohomology (hypercohomology and compactly supported hypercohomology of sheaf complexes; mod-2 periodization)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Hypercohomology (hypercohomology of bounded-below complexes of sheaves on schemes via injective resolutions)
- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Derived global sections of the structure sheaf of a higher stack (RΓ(X,O)=lim_{Spec B→X} B for a presheaf of spaces X on affine A-schemes, valued in coconnective derived commutative A-algebras; recovers coherent cohomology of a scheme with cup product)
- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Compactly supported cohomology (compactly supported cohomology H^i_c(Y_an;C) of the constant sheaf on a complex variety)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Hypercohomology (hypercohomology and compactly supported hypercohomology of constructible complexes; 2-periodized sums)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Hypercohomology (hypercohomology of constructible Q-complexes, with H^*(Y,Rf_*Q_X)=H^*(X,Q))
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Cohomology with local coefficients (cohomology of local systems and hypercohomology of bounded constructible complexes, Betti or ℓ-adic)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Sheaf cohomology (coherent sheaf cohomology H^i(S,F) on a projective surface, with χ(F))
- [Pramod N. Achar, William Hardesty, *Silting complexes of coherent sheaves and the Humphreys conjecture*, Duke Mathematical Journal 173 (2024), no. 12](https://doi.org/10.1215/00127094-2023-0060): as Hypercohomology (G_m-equivariant complexes on N, totalized by cohomological plus internal degree)

### Derived tensor product of modules

Also: Derived tensor product; ⊗^L; Left derived tensor product; Tor.  
For a sheaf of rings (or ring, dg algebra, or algebroid) A, a complex M of right A-modules and a complex N of left A-modules, M⊗^L_AN is the total tensor complex after replacing M (or N) by a K-flat resolution; it is the left derived functor of ⊗_A, well defined in the derived category of modules over the centre (e.g. C or C((ℏ))). For commutative A it gives the monoidal structure of D(A), and scalar extension along A→B is B⊗^L_A(−).

Built on: Derived category of an abelian category; Algebroid stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DerivedModuleAlgebra §0.2 Derived tensor products on module derived categories](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (narrower); [EnhancedDerivedSheaves §0.3 Tensor, internal Hom and derived limits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (narrower); [DGAInfinity §5.1 Derived categories of DG and `A∞` modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [VStackSheavesAndLisseCategories §Analytic measures and complete modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (narrower).  
Status of the work: planned for EnhancedDerivedSheaves, after §0.3.  
Needed by 25 papers (checked):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Derived tensor product (right/left modules over sheaves of algebras or algebroids (Ŵ_S, right structure via the adjoint ℏ↦−ℏ); also scalar extension of sheaf complexes)
- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Derived tensor product (complexes of O_{X×Y}-modules)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Derived tensor product (E⊗^L F of complexes of O_X-modules, with a perfect or locally free factor)
- [David Ben-Zvi, Harrison Chen, David Helm, David Nadler, *Coherent Springer theory and the categorical Deligne-Langlands correspondence*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01224-2): as Derived tensor product (complexes of modules and sheaves, including −⊗^L_H S for an H-action)
- [D. Lukas B. Brantner, Akhil Mathew, *Deformation theory and partition Lie algebras*, Acta Mathematica 235 (2025), no. 1](https://doi.org/10.4310/acta.2025.v235.n1.a1): as Derived tensor product (complexes and module spectra over a field k and over a base A, with internal Hom and duals)
- [Baptiste Calmès, Emanuele Dotto, Yonatan Harpaz, Fabian Hebestreit, Markus Land, Kristian Moi, Denis Nardin, Thomas Nikolaus, Wolfgang Steimle, *Hermitian K-theory for stable $\infty $-categories III: Grothendieck—Witt groups of rings*, Annals of Mathematics 204 (2026), no. 1](https://doi.org/10.4007/annals.2026.204.1.2): as Derived tensor product (derived tensor products over Z of complexes, e.g. R⊗^L_Z R)
- [Linquan Ma, Peter M. McDonald, Rebecca R.G., Karl Schwede, *The Briançon-Skoda theorem for pseudo-rational and Du Bois singularities and uniformity in excellent rings*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10035): as Derived tensor product (D(R) of a commutative Noetherian ring, one factor a bounded complex of finite free modules or R/J)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Derived tensor product (complexes of O_{X×Y}-modules on smooth varieties)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Derived tensor product (transfer-module formula over the noncommutative D_X)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Derived tensor product (derived tensor of complexes, and the completed derived tensor product over an analytic ring)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived tensor product (unbounded complexes)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived tensor product (unbounded complexes)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2018)](https://www.numdam.org/volume/PMIHES_2018__128_/): as Derived tensor product (complexes over period rings)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Integral p-adic étale cohomology of Drinfeld symmetric spaces*, Duke Mathematical Journal (2021)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived tensor product (complexes of modules and sheaves using K-flat replacements)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Derived tensor product (module and sheaf complexes, with perfect duals)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Derived tensor product (complexes of sheaves on formal schemes, particularly derived intersections of special cycles)
- [Chao Li, Wei Zhang, *On the arithmetic Siegel–Weil formula for GSpin Shimura varieties*, Inventiones Mathematicae (2022)](https://www.math.columbia.edu/~chaoli/): as Derived tensor product (complexes of sheaves on formal schemes, particularly derived intersections of special cycles)
- [Chao Li, Wei Zhang, *Kudla–Rapoport cycles and derivatives of local densities*, Journal of the American Mathematical Society (2022)](https://www.math.columbia.edu/~chaoli/): as Derived tensor product (complexes of sheaves on formal schemes, particularly derived intersections of special cycles)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Derived tensor product (complexes of modules and relative smash products of module spectra)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Derived tensor product (étale sheaf tensor products and derived coefficient reduction)
- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Smash product of spectra (smash product of spectra, the derived tensor product over the sphere spectrum)
- [Weibo Fu, *Sharp bounds for multiplicities of Bianchi modular forms*, Annals of Mathematics 200 (2024), no. 1](https://annals.math.princeton.edu/2024/200-1/p03): as Tor functor (Tor_i over a possibly noncommutative Iwasawa algebra, with right/left module conventions)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Derived tensor product (weight specialization of a perfect complex)
- [Wei Zhang, *Weil representation and Arithmetic Fundamental Lemma*, Annals of Mathematics 193 (2021), no. 3](https://annals.math.princeton.edu/2021/193-3/p05): as Derived tensor product (Sheafwise derived tensor over O_M on a formal scheme; negative cohomology gives Tor_j)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Derived tensor product (derived tensor products of structure sheaves of closed formal subschemes, in bounded coherent complexes or K-groups)

### Kähler form

Also: Kähler metric; Kähler structure; Kähler manifold; Kähler surface.  
A Kähler form on a complex manifold is a smooth real closed (1,1)-form with positive-definite Hermitian coefficient matrix at every point. It determines the Kähler metric by g(u,v)=ω(u,Jv).

Built on: Real (1,1)-form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ComplexKahlerGeometry §6.1 Local Kähler and curvature identities (K6.0)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (same).  
Needed by 23 papers (checked):

- [Bin Guo, Duong H. Phong, Freid Tong, *On L∞ estimates for complex Monge–Ampère equations*, Annals of Mathematics 198 (2023), no. 1](https://doi.org/10.4007/annals.2023.198.1.4): as Kähler form (compact Kähler backgrounds)
- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Kähler form (general)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Kähler manifold (compact Kähler manifolds, i.e. complex manifolds with a Kähler metric)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Kähler metric (general (Kähler metric with closed associated (1,1)-form; Hermitian form linear in the second slot))
- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Kähler metric (Kähler metrics on complex manifolds and Kähler submanifolds; local potential ω=√−1∂∂̄φ)
- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Kähler manifold (Kähler manifold: a complex manifold admitting a Kähler form)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Kähler metric (Kähler metric: Hermitian metric with closed fundamental form, together with its Ricci curvature)
- [Sung-Yeon Kim, *Rationality of proper holomorphic maps between bounded symmetric domains of type one*, Duke Mathematical Journal 174 (2025), no. 8](https://doi.org/10.1215/00127094-2024-0060): as Kähler metric (Riemannian formulation on complex manifolds)
- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Kähler metric (Hermitian-matrix formulation on domains in C²)
- [Yu Li, Bing Wang, *On Kähler Ricci shrinker surfaces*, Acta Mathematica 236 (2026), no. 1](https://doi.org/10.4310/acta.2026.v236.n1.a1): as Kähler manifold (general, Kähler surfaces used)
- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Kähler metric (general, with the compatible J and ω retained)
- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Kähler metric (Kähler forms and Kähler classes on compact manifolds; potentials ω+dd^cφ with dd^c=(i/π)∂∂̄)
- [Song Sun, Ruobing Zhang, *Collapsing geometry of hyperkähler 4-manifolds and applications*, Acta Mathematica 232 (2024), no. 2](https://doi.org/10.4310/acta.2024.v232.n2.a2): as Kähler manifold (general)
- [Tristan C. Collins, Yang Li, *Complete Calabi–Yau metrics in the complement of two divisors*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0020): as Kähler metric (Kähler metric on a complex manifold, with local dd^c potential)
- [Gao Chen, Jeff Viaclovsky, Ruobing Zhang, *Torelli-type theorems for gravitational instantons with quadratic volume growth*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0020): as Kähler manifold (general)
- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Kähler metric (Kähler metrics/forms on compact complex manifolds, form identified with its Riemannian metric)
- [Chris Kottke, Frédéric Rochon, *\(L^{2}\)-Cohomology of quasi-fibered boundary metrics*, Inventiones mathematicae 236 (2024), no. 3](https://doi.org/10.1007/s00222-024-01253-5): as Kähler metric (general Kähler metrics on complex manifolds)
- [Tristan Humbert, *Katok’s entropy conjecture near real and complex hyperbolic metrics*, Duke Mathematical Journal 175 (2026), no. 1](https://doi.org/10.1215/00127094-2025-0023): as Kähler metric (general)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Kähler metric (positive definite Hermitian metric with closed (1,1)-form ω, g(u,v)=ω(u,Jv))
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Kähler manifold (compact connected Kähler manifolds)
- [Diarmuid Crowley, Sebastian Goette, Johannes Nordström, *An analytic invariant of \(G_{2}\) manifolds*, Inventiones mathematicae 239 (2025), no. 3](https://doi.org/10.1007/s00222-024-01310-z): as Kähler manifold (Kähler threefolds and K3 surfaces, g(u,v)=ω(u,Iv))
- [François Charles, *Birational boundedness for holomorphic symplectic varieties, Zarhin’s trick for K3 surfaces, and the Tate conjecture*, Annals of Mathematics 184 (2016), no. 2](https://annals.math.princeton.edu/2016/184-2/p04): as Kähler manifold (general)
- [Zhiyu Zhang, *Maximal parahoric arithmetic transfers, resolutions and modularity*, Duke Mathematical Journal 174 (2025), no. 1](https://doi.org/10.1215/00127094-2024-0023): as Kähler metric (invariant Kähler metric on the unitary symmetric domain and its quotients, used for harmonic representatives)

### Canonical divisor

Let X be a locally noetherian normal integral scheme with a specified coherent rank-one reflexive canonical sheaf ω_X. A canonical Weil divisor is a divisor K_X whose associated rank-one reflexive sheaf O_X(K_X) is isomorphic to ω_X, and its class is determined up to linear equivalence. For a proper birational comparison, identify the generic canonical lines compatibly and use the same nonzero rational section to choose representatives, so that pushforward preserves the chosen canonical divisor.

Built on: Dualizing sheaf; Reflexive sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.4.  
Needed by 20 papers (checked and corrected):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Canonical divisor (normal excellent schemes with compatible birational representatives)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Canonical divisor (normal varieties, rational top-form convention)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Canonical divisor (normal varieties and relative canonical divisors over a DVR)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Canonical divisor (canonical sheaf extracted from a generically degree-zero normalized dualizing complex)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Canonical divisor (normal varieties, divisor of a rational top form)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Canonical divisor (normal surfaces and Gorenstein normal crossing schemes; 'K_Y+D trivial' means ω_Y(D)≅O_Y)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Canonical divisor (normal varieties; K_X·C for curves in the smooth locus of a possibly non-normal X)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Canonical divisor (normal varieties, divisor of a rational top form)
- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Canonical divisor (complete normal local domains: Weil divisor K_R with R(K_R)≅ω_R)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Canonical divisor (normal varieties, O_X(K_X)≅ω_X, up to linear equivalence)
- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Canonical divisor (normal (affine cone) varieties; divisor of a rational top-degree form)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Canonical divisor (normal complex varieties, rational top-form convention)
- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as Canonical bundle (canonical bundle ω_X=∧ⁿΩ¹ of a smooth complex n-fold; canonical divisors of rational top forms)
- [Purnaprajna Bangere, Justin Lacini, *Syzygies of adjoint linear series on projective varieties*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0035): as Canonical divisor (smooth complex projective varieties; K_X up to linear equivalence with O_X(K_X)≅ω_X=det Ω_X)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Canonical divisor (normal varieties in characteristic zero, rational top-form convention, compatible choices on birational models)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Canonical divisor (normal complex varieties, O_X(K_X)≅Ω^[n]_X)
- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Canonical divisor (smooth and normal complex varieties; K_Y Cartier on contraction targets)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Canonical divisor (normal varieties, rational top-form convention on the smooth locus)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, Ruxuan Zhang, *The \(D\)-equivalence conjecture for hyper-Kähler varieties via hyperholomorphic bundles*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01339-8): as Canonical bundle (canonical bundle ∧^dΩ¹ of a smooth variety and its triviality)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Canonical divisor (normal varieties, divisor of a rational top form on the smooth locus)

### Derived category of an abelian category

Also: Derived category; Derived ∞-category; D(X;R); Derived category of sheaves; Derived infinity-category; Derived ∞-category D(A).  
For an abelian category A, with universes chosen so the localization exists, D(A) is the category of cochain complexes localized at quasi-isomorphisms; the bounded variants impose the corresponding cohomological bounds. For Grothendieck A its stable infinity-category is the enhanced localization, equivalently modeled by K-injective complexes. A tensor product on A gives a derived monoidal structure only with suitable exactness or compatible derived-tensor hypotheses, such as a monoidal K-flat replacement theory; the underived tensor product does not automatically descend.

Built on: Localization of an infinity-category.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LocallyAnalyticDistributions §Left hearts and strict exactness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LocallyAnalyticDistributions) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 17 papers (checked and corrected):

- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Derived category (stable ∞-category of complexes of sheaves of R-modules on a complex manifold (R=C, C[[ℏ]], C((ℏ)))); Derived representation category (Rep(Z)=D(C[T,T^{−1}]) of complexes with an automorphism T, monoidal by ⊗ over C with T⊗T)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Mixed Hodge module complex (D^b(MHM(X)) with the MHM t-structure, and Davison's locally finite bounded-above completion)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Derived infinity-category (derived ∞-categories of sheaves and modules used for solid and sheaf realizations and descent)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Bounded derived category (bounded derived category D^b(Coh) of coherent sheaves on toric varieties/stacks, as a triangulated category)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, Ruxuan Zhang, *The \(D\)-equivalence conjecture for hyper-Kähler varieties via hyperholomorphic bundles*, Inventiones mathematicae 241 (2025), no. 1](https://doi.org/10.1007/s00222-025-01339-8): as Bounded derived category of coherent sheaves (bounded derived category D^b(Coh X) of a smooth projective complex variety, as a ℂ-linear triangulated category); Bounded derived category of twisted coherent sheaves (bounded derived category D^b(X,α) of the abelian category of α-twisted coherent sheaves)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Derived infinity-category (complexes of étale sheaves)
- [Federico Binda, Hiroki Kato, Alberto Vezzani, *On the p-adic weight-monodromy conjecture for complete intersections in toric varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/241-2): as Derived category of (phi,N)-modules (complexes of (φ,N)-modules with both operators retained)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomology of p-adic Stein spaces*, Inventiones Mathematicae (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Derived category of locally convex spaces (strict derived category of locally convex nonarchimedean spaces with its left heart)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Topological derived category (strict derived category of locally convex nonarchimedean spaces with its left heart)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Derived category (unbounded complexes of modules, sheaves or smooth representations); Étale derived category of a diamond (étale derived category of diamonds and v-stacks with prime-to-p torsion coefficients)
- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Derived category (stable infinity-category enhancement of module complexes)
- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Derived category (stable ∞-category enhancement of module complexes)
- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Derived ∞-category (unbounded stable infinity category of modules or étale sheaves)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Derived infinity-category (unbounded stable infinity-category and derived coefficient hypersheaves)
- [Bhargav Bhatt, Matthew Morrow, Peter Scholze, *Topological Hochschild homology and integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__129_/): as Derived category (stable infinity-category of modules)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Constructible derived category (bounded constructible étale sheaf complexes, with stack-local and bounded ind-scheme variants)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Etale derived category of a scheme (left-completed derived category D(Z_et,Λ) of étale sheaves of Λ-modules on a scheme Z)

### Harish-Chandra module

Also: Harish–Chandra module.  
For a real reductive group with complexified Lie algebra g and maximal compact subgroup K, a Harish-Chandra module is a finitely generated U(g)-module with a locally finite admissible K-action. The differential of the K-action agrees with the restricted Lie algebra action, and k(Xv)=(Ad(k)X)(kv); admissible means finite multiplicities of irreducible K-types. If finite multiplicities are omitted one has the broader finitely generated (g,K)-module convention.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [AutomorphicFormsOnReductiveGroups §2.1 Compact-finite vectors and admissibility](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicFormsOnReductiveGroups) (same).  
Status of the work: defined in AutomorphicFormsOnReductiveGroups §2.1.  
Needed by 17 papers (checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Harish-Chandra module (finitely generated (g,K)-modules for real reductive groups)
- [Raphaël Beuzart-Plessis, Yifeng Liu, Wei Zhang, Xinwen Zhu, *Isolation of cuspidal spectrum, with application to the Gan–Gross–Prasad conjecture*, Annals of Mathematics 194 (2021), no. 2](https://doi.org/10.4007/annals.2021.194.2.5): as Harish–Chandra module (finite-length admissible modules)
- [Atsushi Ichino, Kartik Prasanna, *Hodge classes and the Jacquet–Langlands correspondence*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Harish-Chandra module (admissible archimedean (g,K)-module)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Harish–Chandra module (K-finite admissible module of a real unitary representation)
- [Raphaël Beuzart-Plessis and Pierre-Henri Chaudouard, *The global Gan-Gross-Prasad conjecture for unitary groups. II. From Eisenstein series to Bessel periods*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Harish-Chandra module (admissible finitely generated (g,K)-module)
- [Raphaël Beuzart-Plessis, Pierre-Henri Chaudouard, Michał Zydor, *The global Gan-Gross-Prasad conjecture for unitary groups: the endoscopic case*, Publications Mathématiques de l'IHÉS (2022)](https://pmihes.centre-mersenne.org/volume/PMIHES_2022__135_/): as Harish-Chandra module (admissible finitely generated (g,K)-module)
- [Gaëtan Chenevier, Olivier Taïbi, *Discrete series multiplicities for classical groups over Z and level 1 algebraic cusp forms*, Publications Mathématiques de l'IHÉS (2020)](https://pmihes.centre-mersenne.org/volume/PMIHES_2020__131_/): as Harish-Chandra module (admissible finitely generated modules for real local factors)
- [Wee Teck Gan, Gordan Savin, *The Local Langlands Conjecture for G_2*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878?pageNum=2): as Harish-Chandra module (archimedean admissible representations)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Harish-Chandra module (archimedean GL_n with maximal compact U(n) or O(n))
- [George Boxer, Frank Calegari, Toby Gee, James Newton and Jack A. Thorne, *The Ramanujan and Sato–Tate Conjectures for Bianchi modular forms*, Forum of Mathematics, Pi (2025)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A7437561531A68DB41E0D4DF3EE3A83E): as Harish-Chandra module (admissible archimedean (g,K)-module of finite generation)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as Harish-Chandra module (Finitely generated (g,K)-module and admissibility)
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Harish-Chandra module (archimedean GL_n)
- [Ellen Eischen, Michael Harris, Jianshu Li, Christopher Skinner, *p-adic L-functions for unitary groups*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Harish-Chandra module (K_h includes center and may omit components of full maximal compact)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Harish-Chandra module (finitely generated admissible (g,K)-module)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Harish-Chandra module (admissible archimedean (g,K)-modules)
- [Lie Qian, *Potential automorphy for GL_n*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Harish–Chandra module (admissible finitely generated archimedean modules)
- [Peter Scholze, *On torsion in the cohomology of locally symmetric varieties*, Annals of Mathematics 182 (2015), 945–1066](https://annals.math.princeton.edu/wp-content/uploads/annals-v182-n3-p03-p.pdf): as Harish–Chandra module (admissible, finitely generated (g,K)-modules)

### De Rham representation

Also: de Rham representation; de Rham admissibility.  
Let K be a complete discretely valued extension of Q_p with perfect residue field and V a finite-dimensional continuous Q_p-representation of G_K. It is de Rham if D_dR(V)=(B_dR⊗_{Q_p}V)^{G_K} has K-dimension dim_Qp V; D_dR(V) has the filtration induced by B_dR. Coefficient-field and reductive-group variants use scalar extension or require this for every algebraic representation.

Built on: De Rham period ring.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [PadicPeriodRings §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PadicPeriodRings) (wider).  
Status of the work: planned for PadicHodgeTheory, after §4.5.  
Needed by 15 papers (checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as De Rham representation (p-adic representations over local fields with full de Rham invariants)
- [Lue Pan, *On locally analytic vectors of the completed cohomology of modular curves II*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.3): as de Rham representation and Hodge filtration (two-dimensional representations with weights 0 and k)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as de Rham representation (finite-dimensional representations with L-coefficients)
- [Daniel Disegni, Yifeng Liu, *A p-adic arithmetic inner product formula*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as De Rham representation (full-rank de Rham period module with coefficient extensions)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as de Rham equivariant vector bundle (semilinear B_dR realization of a continuous G_K-equivariant Fargues–Fontaine bundle)
- [Pierre Colmez, Gabriel Dospinescu, Wiesława Nizioł, *Cohomologie p-adique de la tour de Drinfeld: le cas de la dimension 1*, Journal of the American Mathematical Society (2020)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as de Rham representation (finite-dimensional representations with coefficients in a p-adic field)
- [Yiwen Ding, *p-Adic Hodge parameters in the crystabelline representations of GL_n*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__142_/): as de Rham representation (Galois representations and possibly non-étale (φ,Γ)-modules via their B-pairs)
- [Gabriel Dospinescu, Arthur-César Le Bras, *Revêtements du demi-plan de Drinfeld et correspondance de Langlands p-adique*, Annals of Mathematics 186 (2017), no. 2](https://annals.math.princeton.edu/2017/186-2/p01): as de Rham representation (finite-dimensional representations with coefficients in a p-adic field)
- [George Boxer, Frank Calegari, Toby Gee, Vincent Pilloni, *Abelian surfaces over totally real fields are potentially modular*, arXiv:1812.09269](https://arxiv.org/abs/1812.09269): as de Rham representation (de Rham p-adic representation with coefficient-field refinement)
- [George Boxer, Frank Calegari, Toby Gee and Vincent Pilloni, *Modularity theorems for abelian surfaces*, arXiv:2502.20645](https://arxiv.org/abs/2502.20645): as de Rham representation (Finite-dimensional p-adic representations)
- [Ana Caraiani and James Newton, *On the modularity of elliptic curves over imaginary quadratic fields*, arXiv:2301.10509](https://arxiv.org/abs/2301.10509): as De Rham representation (De Rham comparison with finite coefficient-algebra coefficients)
- [Najmuddin Fakhruddin, Chandrashekhar Khare, Stefan Patrikis, *Lifting and automorphy of reducible mod p Galois representations over global fields*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/228-1): as De Rham representation (linear and reductive-group-valued representations tested in algebraic representations)
- [Kentaro Nakamura, *Zeta morphisms for rank two universal deformations*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as de Rham period module (filtered period module of a newform representation)
- [Ruochuan Liu, Xinwen Zhu, *Rigidity and a Riemann–Hilbert correspondence for p-adic local systems*, Inventiones Mathematicae (2017)](https://link.springer.com/article/10.1007/s00222-016-0671-7): as De Rham representation (finite-dimensional Q_p representations of G_k)
- [Peter Scholze, *p-adic Hodge theory for rigid-analytic varieties*, Forum of Mathematics, Pi 1 (2013), e1](https://people.mpim-bonn.mpg.de/scholze/pAdicHodgeTheory.pdf): as de Rham representation (continuous finite-dimensional Q_p-representation)

### Semisimplification

Also: Semisimplification of a representation; Jordan–Hölder semisimplification.  
For a finite-length object M in an abelian category, its semisimplification is the direct sum of the simple quotients in a composition series. Jordan–Hölder makes its isomorphism class independent of the series, but there is generally no canonical splitting map from M.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticGaloisRepresentations §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [MordellLawrenceVenkateshPartII §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MordellLawrenceVenkateshPartII) (narrower).  
Status of the work: planned for BridgelandStability, after §3.3.  
Needed by 15 papers (checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Semisimplification (finite-length representations and cohomological realizations)
- [Christopher Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.1): as Semisimplification of a representation (finite-dimensional residual representations)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for Hilbert modular forms*, Annals of Mathematics 203 (2026), no. 1](https://doi.org/10.4007/annals.2026.203.1.4): as Semisimplification (finite-length representations)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Jordan–Hölder multiplicity (Jordan–Hölder multiplicities for topologically finite-length locally analytic representations)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Local models for Galois deformation rings and applications*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Semisimplification (finite-length representations, retaining Jordan–Hölder multiplicities)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups*, Annals of Mathematics 194 (2021), no. 3](https://annals.math.princeton.edu/2021/194-3/p06): as Semisimplification (finite-length representations, retaining Jordan–Hölder multiplicities)
- [Chao Li, Yifeng Liu, *Chow groups and L-derivatives of automorphic motives for unitary groups, II*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Semisimplification (finite-length representations, retaining Jordan–Hölder multiplicities)
- [Daniel Le, Bao V. Le Hung, Brandon Levin, Stefano Morra, *Serre weights and Breuil’s lattice conjecture in dimension three*, Forum of Mathematics, Pi (2020)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/85BC64C1D182D4DE7F91091602ED00B0): as Semisimplified reduction (semisimplification after stable-lattice reduction; Jordan–Hölder factors)
- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as G-semisimplification (G-valued semisimplification by projection from a minimal R-parabolic to a Levi)
- [Patrick B. Allen, Frank Calegari, Ana Caraiani, Toby Gee, David Helm, Bao V. Le Hung, James Newton, Peter Scholze, Richard Taylor, Jack A. Thorne, *Potential automorphy over CM fields*, Annals of Mathematics 197 (2023), no. 3](https://annals.math.princeton.edu/2023/197-3/p02): as Semisimplification (finite-dimensional representation)
- [Christophe Breuil, Brian Conrad, Fred Diamond and Richard Taylor, *On the modularity of elliptic curves over Q: wild 3-adic exercises*, Journal of the American Mathematical Society 14 (2001), 843–939](https://www.ams.org/journals/jams/2001-14-04/S0894-0347-01-00370-8/): as Semisimplification (Finite-dimensional representations)
- [Francesc Castella, Giada Grossi, Jaehoon Lee, Christopher Skinner, *On the anticyclotomic Iwasawa theory of rational elliptic curves at Eisenstein primes*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/227-2): as Semisimplification (Two residual characters phi and omega phi^(-1))
- [Laurent Clozel and Jack A. Thorne, *Level-raising and symmetric power functoriality, III*, Duke Mathematical Journal (2017)](https://www.maths.cam.ac.uk/person/jat58?page=3): as Semisimplification (finite-length representation)
- [James Newton, Jack A. Thorne, *Symmetric power functoriality for holomorphic modular forms, II*, Publications Mathématiques de l'IHÉS (2021)](https://pmihes.centre-mersenne.org/volume/PMIHES_2021__134_/): as Semisimplification (finite-length Jordan–Hölder semisimplification)
- [Lie Qian, *Potential automorphy for GL_n*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/231-3): as Semisimplification (finite-length composition factors)

### Affine GIT quotient

Also: Geometric invariant theory quotient; Affine categorical quotient; X//G; Affine invariant-theory quotient; Affine invariant-theoretic quotient; Affine invariant quotient; Invariant quotient.  
For a reductive group G acting on an affine variety X=Spec A over a field, the affine GIT quotient is X//G=Spec(A^G) with the G-invariant morphism π:X→X//G. A^G is finitely generated, π is a categorical and good quotient, and the points of X//G correspond to closed G-orbits; on the stable locus π is a geometric quotient.

Built on: Geometric quotient by a group scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ArithmeticGaloisRepresentations §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArithmeticGaloisRepresentations) (narrower); [LanglandsParameterStacks §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks); [LanglandsParameterStacks §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LanglandsParameterStacks) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for ReductiveGroups, after §6.2.  
Needed by 14 papers (checked):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Geometric invariant theory quotient (tuples in GL_r(C)^{2g} by simultaneous conjugation)
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Affine GIT quotient (GL_n and products of centralizers acting on affine complex varieties; geometric quotient on the generic locus)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Affine GIT quotient (complex affine varieties with reductive group actions)
- [Ryo Yamagishi, *Moduli of G-constellations and crepant resolutions II: The Craw–Ishii conjecture*, Duke Mathematical Journal 174 (2025), no. 2](https://doi.org/10.1215/00127094-2024-0028): as GIT quotient (quotient twisted by a character: Z//_χH=Proj ⊕_{k≥0} C[Z]_{χ^k} for a reductive H acting on affine Z)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Affine invariant-theoretic quotient (possibly disconnected reductive groups acting on affine varieties)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Affine GIT quotient (conjugation action of GL_r(C) on affine complex varieties (representation varieties))
- [Vytautas Paškūnas and Julian Quast, *On local Galois deformation rings: generalised reductive groups*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Affine invariant-theory quotient (G^0-conjugation quotient of a representation scheme)
- [David Treumann and Akshay Venkatesh, *Functoriality, Smith theory, and the Brauer homomorphism*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p04): as Affine invariant-theoretic quotient (dual-group conjugation quotient of a Frobenius component)
- [Mark Kisin, Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://annals.math.princeton.edu/2025/202-3/p03): as Semisimple conjugacy quotient (conjugation quotient of a reductive group); Affine invariant quotient (reductive affine action in characteristic zero)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical ℓ-adic local systems on adjoint Shimura varieties*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/242-1): as Conjugation quotient (conjugation quotient over Q)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Invariant quotient (dual-group diagonal left-right action on powers of the dual group)
- [Paul D. Nelson, Akshay Venkatesh, *The orbit method and analysis of automorphic forms*, Acta Mathematica 226 (2021)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=226&year=2021): as Invariant quotient (coadjoint quotient and its real form identified with a Cartan quotient)
- [Rodolphe Richard, Andrei Yafaev, *Generalised André-Pink-Zannier conjecture for Shimura varieties of Abelian type*, Publications Mathématiques de l'IHÉS (2025)](https://pmihes.centre-mersenne.org/volume/PMIHES_2025__141_/): as Affine homogeneous quotient (Spec(Z_p[G] intersect Q_p[G]^F) as an integral model of G/F)
- [Christian Klevdal, Stefan Patrikis, *Compatibility of canonical \(\ell \)-adic local systems on adjoint Shimura varieties*, Inventiones mathematicae 242 (2025), no. 1](https://doi.org/10.1007/s00222-025-01357-6): as Conjugation invariant quotient (conjugation quotient H//H of a reductive Q-group; Q-rational semisimple classes)

### Dualizing sheaf

For a Cohen–Macaulay scheme of pure dimension d with a normalized dualizing complex, the dualizing sheaf is its degree −d cohomology; for a Gorenstein morphism the relative dualizing sheaf is invertible. On a nodal curve it is the sheaf of differentials on the normalization allowed simple poles above nodes with opposite residues, and the same description descends on a tame twisted curve.

Built on: Derived category; Invertible sheaf; Twisted curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §2.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [CrystallineCohomologyPartII §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomologyPartII) (narrower); [DeformationAndDerivedPatchingAlgebra §3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeformationAndDerivedPatchingAlgebra) (narrower); [ComplexManifolds §7.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexManifolds) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.4.  
Needed by 14 papers (checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Dualizing sheaf (nodal possibly twisted curves)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Canonical sheaf (canonical sheaf of normal integral schemes with normalized dualizing complex); Relative dualizing sheaf (relative surface dualizing sheaf and relative S₂ extension used in reflexive powers)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Canonical bundle (canonical bundle of a smooth relative scheme or Deligne–Mumford stack)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Dualizing sheaf (canonical sheaf of a possibly non-Cohen–Macaulay normal variety; relative DVR case)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Relative dualizing sheaf (relative dualizing line bundle of nodal families)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Canonical sheaf (canonical line bundle of a smooth or nodal (Gorenstein) threefold: ∧³Ω¹ on the smooth locus extended reflexively, invertible; K_X its divisor class)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Relative dualizing sheaf (relative dualizing line bundle ω_π of a flat proper family of nodal curves)
- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Canonical module (canonical module ω_R=Hom_R(H^d_m(R),E_R(k)) of a complete local ring, rank-one reflexive on a normal domain)
- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Canonical bundle (canonical line bundle K_X=∧^3Ω^1_{X/C} of a smooth complex threefold)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Canonical bundle (holomorphic canonical bundle Lambda^m T^*X of a complex manifold; its triviality)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Canonical bundle (canonical bundle ω_X=∧^nΩ^1 of a smooth complex variety; its triviality ω_X≅O_X)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Dualizing sheaf (H^{−n}(ω_X^•) on pure n-dimensional varieties; invertible for Gorenstein X)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Dualizing line bundle (invertible dualizing sheaf ω_C of a nodal curve, twisted by the markings); Canonical line bundle (canonical bundle det Ω¹ of a smooth complex surface, and its dual)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Relative dualizing sheaf (relative dualizing line bundle ω_π of nodal and twisted curve families, and the log version ω_π(Σx_i))

### Rational Cartier divisor

Also: Q-Cartier divisor.  
On a normal locally Noetherian integral scheme, a rational Weil divisor is Q-Cartier if locally a positive integer multiple is an integral Cartier divisor. On a quasi-compact such scheme one can choose a single positive integer m globally; alternatively one may explicitly require this stronger global-multiple convention. Wherever Cartier pullback is defined, pull back local Cartier multiples and divide by their integers; the results agree on overlaps and are independent of the choices.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §0.7.  
Needed by 14 papers (checked and corrected):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Rational Cartier divisor (Q-Weil divisors with a Cartier multiple)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Rational Cartier divisor (normal varieties and rational canonical divisors)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Q-Cartier divisor (rational divisors and pullback by Cartier multiples)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Q-Cartier divisor (general)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Q-Cartier divisor (rational Weil divisors with a Cartier multiple; pullback and intersection numbers by division)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Q-Cartier divisor (Q-divisors on normal or demi-normal varieties; ampleness via a Cartier multiple)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Q-Cartier divisor (rational Weil divisors on normal varieties with a Cartier multiple)
- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Q-Cartier divisor (rational Weil divisors on Spec of a normal local ring (nD principal))
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Q-Cartier divisor (Q-Weil divisors with a Cartier multiple)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Q-Cartier divisor (with pullback (1/m)π^*(mD) to a resolution)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Q-Cartier divisor (general; in particular a Q-Cartier canonical divisor)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Q-Cartier divisor (general, with pullback (1/m)f^*(mD))
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Q-Cartier divisor (Q-Cartier Q-divisors on normal varieties)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Rational Cartier divisor (general, with pullback (1/m)f^*(mD))

### Slope stability

Also: Mumford–Takemoto stability; μ-stability; Slope semistability; Slope-stable vector bundle; Mumford stability; μ-stable vector bundle; Slope of a vector bundle; Slope stability of a vector bundle.  
On a smooth projective variety X of dimension n with ample class H, the slope of a coherent sheaf E of positive rank is μ_H(E)=c_1(E)·H^{n−1}/rk(E) (some normalizations divide by H^n), and +∞ for torsion sheaves. A torsion-free sheaf E is μ-semistable (resp. stable) if μ_H(F)≤μ_H(E) (resp. <) for every nonzero subsheaf F of smaller rank; equivalently μ_H(F)≤μ_H(E/F) for every nontrivial short exact sequence 0→F→E→E/F→0.

Built on: Chern class; Torsion-free sheaf; Intersection number.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AutomorphicLFunctionsAndLocalFactors §AL.3.10.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicLFunctionsAndLocalFactors) (narrower); [GlobalShtukasAndFunctionFieldLanglands §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (narrower); [EndoscopicTransferAndUnitaryTraceComparison §3.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [VectorBundlesAndIsocrystals §Rank, determinant degree and rational slope](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §5.4.  
Needed by 13 papers (checked):

- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Slope semistability (threefolds, μ_H=ch_1·H^2/(ch_0H^3))
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Slope stability (stability of twisted Higgs bundles on a curve via θ-invariant subsheaves)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Slope (the slope μ(E)=deg(E)/rank(E) of a vector bundle on a curve); Semistable vector bundle (slope-semistable holomorphic vector bundles on smooth proper curves)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Semistable Higgs bundle (semistable (degree-zero) Higgs vector bundles on a p-adic curve)
- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Slope stability (rank two (and general rank) on a smooth projective complex curve; line-subbundle test in rank two)
- [Pierre Colmez, Wiesława Nizioł, *On the cohomology of p-adic analytic spaces, II: The C_st-conjecture*, Duke Mathematical Journal (2025)](https://webusers.imj-prg.fr/~wieslawa.niziol/): as Slope of a vector bundle (slope and Harder–Narasimhan slopes on the Fargues–Fontaine curve)
- [Laurent Fargues and Jean-Marc Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018)](https://www.imo.universite-paris-saclay.fr/~fontaine/courbe.pdf): as Slope of a vector bundle (weighted degree divided by rank); Semistable vector bundle (semistability and strict stability tested on saturated subbundles); Harder–Narasimhan filtration (Harder–Narasimhan filtration by saturated subbundles, with optional splitting)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Slope stability (vector-bundle stability and semistable G-bundles with central Newton point); Harder–Narasimhan filtration (Harder–Narasimhan filtration and polygon in families with constant polygon)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Semistable vector bundle (pointwise degree-zero semistability on relative Fargues–Fontaine curves)
- [Vincent Lafforgue, *Chtoucas pour les groupes réductifs et paramétrisation de Langlands globale*, Journal of the American Mathematical Society (2018)](https://www.ams.org/journals/jams/2018-31-03/S0894-0347-2018-00897-5/viewer/): as Slope semistability (slope semistability on a smooth proper curve); Harder–Narasimhan filtration (Harder–Narasimhan filtration; principal-bundle canonical reduction)
- [Hongjie Yu, *Comptage des systèmes locaux ℓ-adiques sur une courbe*, Annals of Mathematics 197 (2023), no. 2](https://annals.math.princeton.edu/2023/197-2/p01): as Slope of a vector bundle (nonzero vector bundles on a smooth projective curve)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Slope semistability (slope semistability on a smooth projective curve)
- [Eva Viehmann, *On Newton strata in the BdR+-Grassmannian*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0005): as Slope vector of a parabolic reduction (G-bundle version: v(E_P)∈π_1(M)_(Γ,Q) for a reduction to a parabolic P)

### Coarse moduli space

A coarse moduli space for an algebraic stack X is a morphism X→M to an algebraic space initial among morphisms to algebraic spaces and inducing a bijection from isomorphism classes of X(Ω) to M(Ω) for every algebraically closed field Ω. It records isomorphism classes rather than the automorphism group attached to each object.

Built on: Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §1.23](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Status of the work: defined in SchemeAndStackFoundations §1.23.  
Needed by 12 papers (checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Coarse moduli space (coarse variety A_g)
- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Coarse moduli space (modular curves and diagonal quotient surfaces)
- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Coarse moduli space (separated finite-inertia curve stacks)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Coarse moduli space (stable-surface moduli)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Coarse moduli space (coarse spaces of finite quotient stacks)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Coarse moduli space (general)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Coarse moduli space (Keel–Mori coarse spaces of DM stacks)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Moduli space (fine or coarse moduli spaces (schemes or algebraic spaces) of sheaves, universal family defined up to a line bundle from the base)
- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Coarse moduli space (quasi-projective coarse space of M_{g,n}; with Q-coefficients its (compactly supported) cohomology and mixed Hodge structure equal those of the stack)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Coarse moduli space (absolute coarse spaces of stacks and relative coarse spaces over a base)
- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Coarse moduli space (DM stacks; relative coarsening X→X_cs over S)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Coarse moduli space (coarse space of the stack of stable coprime Higgs bundles (smooth, equal to scalar rigidification))

### Kawamata log terminal pair

Also: Klt pair.  
Let X be normal and integral in a setting where canonical divisors and pullback of R-Cartier divisors are defined, and let Δ be an effective R-Weil divisor with K_X+Δ R-Cartier. The pair is klt if, for every prime divisor E on every normal proper birational model f:Y→X, the log discrepancy A(E,X,Δ)=1+coeff_E(K_Y−f^*(K_X+Δ)) is positive, using compatible canonical divisors; this includes divisors on X and forces their boundary coefficients to be less than one.

Built on: Log pair; Log discrepancy.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 12 papers (checked and corrected):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Kawamata log terminal pair (effective R-boundaries in the mixed-characteristic MMP)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Kawamata log terminal pair (effective rational pairs)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Kawamata log terminal pair (ordinary discrepancies greater than −1, including divisors on X)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Kawamata log terminal pair (R-boundaries, discrepancies > −1)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Kawamata log terminal singularity (effective rational pairs, all prime divisors over X)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Kawamata log terminal singularity (discrepancies >−1 over exceptional divisors and coefficients <1; also X klt and of klt type; positive characteristic tested on log resolutions when they exist)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Log-terminal singularities (boundary zero: log-terminal Q-Gorenstein variety, all discrepancies > -1 on one (equivalently every) log resolution)
- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Kawamata log terminal singularity (zero boundary: klt Q-Gorenstein isolated singularities (all discrepancies > −1 on some, equivalently any, log resolution))
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Kawamata log terminal singularity (klt Q-Gorenstein varieties (empty boundary) and klt pairs with ℝ-ideals)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Kawamata log terminal pair (effective Q-pairs on complex varieties, discrepancies >−1)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Kawamata log terminal pair (klt and sub-klt pairs with Q-coefficients)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Kawamata log terminal singularity (klt at a closed point, i.e. on an affine neighbourhood; Q-coefficients)

### Mixed Hodge structure on algebraic cohomology

Also: Hodge structure on algebraic cohomology.  
The cohomology of a complex algebraic variety carries its canonical mixed Hodge structure: a rational increasing weight filtration W and a complex decreasing Hodge filtration F inducing a pure Hodge structure of weight m on Gr_m^W. For smooth X with a smooth proper normal-crossing compactification, F is obtained from degree truncation of Ω•(log D) and W from the logarithmic filtration with the cohomological degree shift; the construction extends by descent to the algebraic stacks in question.

Built on: Logarithmic de Rham complex; Normal-crossing divisor; Derived global sections.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [MotivicEtaleKTheory §3.2 Geometric filtered comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicEtaleKTheory) (narrower); [ComplexComparisonPartII §C5.3 Geometric Hodge theory](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §8.1 Exponential cohomology of a pair and its de Rham fibres](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 12 papers (checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Hodge structure on algebraic cohomology (smooth pointed-curve stacks with stable-curve compactifications)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Geometric mixed Hodge structure (rational ordinary and compact-support cohomology, including singular varieties)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Mixed Hodge structure on cohomology (compact supports and compatible finite-group actions)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Hodge structure on cohomology (smooth projective X: pure weight-k integral structure on H^k(X,Z)/torsion via the Hodge decomposition, with Hodge–Riemann polarization on the primitive middle part)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Hodge structure on algebraic cohomology (pure weight-three Hodge structure on H³(X,Z)/torsion of a smooth proper complex threefold, F^p from Ω^{≥p} via the de Rham comparison)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Weight filtration (the Deligne weight filtration W on H*(M_B,Q) of a smooth affine complex variety)
- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Mixed Hodge structure on cohomology (Deligne mixed Hodge structure on ordinary and compactly supported rational cohomology of complex varieties)
- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Mixed Hodge structure on the cohomology of an algebraic variety (Deligne MHS on H^k and H_c^k of complex varieties and separated finite-type DM stacks; weights of H_c^k in [0,k], W_0 H_c and gr^W_2 H_c)
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Geometric mixed Hodge structure (Deligne MHS on H^j and H_c^j of complex varieties, extended to C)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Weight filtration (weight filtration W of Deligne's mixed Hodge structure on H^m(X,Q) of a smooth quasi-projective complex variety)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Canonical mixed Hodge structure (Deligne's MHS on H^m(X,Q) of possibly singular complex varieties, Hodge filtration via the Du Bois complex for proper X)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Hodge decomposition (pure Hodge decomposition of a smooth projective complex surface; algebraic classes in ⊕H^{p,p})

### Chow functoriality

Also: Chow pushforward and pullback.  
Proper pushforward of cycles sends an integral subvariety to its image multiplied by its generic degree if dimensions agree, and to zero otherwise; flat pullback of fixed relative dimension uses the inverse-image fundamental cycle with its generic lengths. These descend to Chow groups, and regular-embedding or lci refined pullbacks supply the additional contravariant operations used on smooth spaces and in stack intersection theory.

Built on: Chow group; Refined Gysin map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §5.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [VirtualFundamentalClass §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass); [VirtualFundamentalClassPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII); [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: planned for SchemeAndStackFoundations, after §5.2.  
Needed by 11 papers (checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Chow functoriality (proper, flat, and smooth-stack intersection-theoretic operations)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Flat pullback of cycles (flat pullback along a vector-bundle projection)
- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Proper pushforward (proper pushforward on rational Chow groups of DM stacks (stabilizer-weighted degrees) and on Borel–Moore homology)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Proper pushforward (proper pushforward on DM stacks with stabilizer-weighted degrees; integration over proper stacks)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Cycle-theoretic pullback (divisorial part (with generic lengths) of the scheme-theoretic preimage of a prime divisor under a dominant morphism; Q-linear extension)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Proper pushforward and fundamental class (proper (finite) pushforward f_* on Chow groups of DM stacks and the class f_*[X]); Pullback on Chow rings (ring homomorphism f^* between Chow rings of smooth DM stacks (Gysin via the graph; flat pullback for open restriction)); Degree map on a proper DM stack (degree map CH_0(X)→Q of a proper DM stack (pushforward to a point, weights 1/|Aut|))
- [János Kollár, Claire Voisin, *Flat pushforwards of Chern classes and the smoothability of cycles below the middle dimension*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.7): as Proper pushforward (proper pushforward of cycles and integral Chow groups); Flat pullback (flat pullback of cycles for flat morphisms of fixed relative dimension, e.g. projective-bundle projections)
- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Proper pushforward of cycles (proper pushforward of cycles, e.g. along closed immersions after base change to a function field); Base change of cycles along a field extension (flat pullback of cycles along a base field extension Y_L -> Y)
- [János Kollár, Zhiyu Tian, *Stable maps of curves and algebraic equivalence of 1-cycles*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0045): as Base change of a cycle (flat pullback along a base field extension X_K→X, on cycles modulo algebraic equivalence)
- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Proper pushforward of cycles (proper pushforward of cycles, descending to Chow and numerical groups); Flat pullback of cycles (flat pullback along the projections X×X→X)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Proper pushforward of cycles (proper pushforward of cycles, descending to Chow groups)

### Hermitian metric on a vector bundle

Also: Hermitian metric; Hermitian structure; Hermitian metric on a complex manifold; Hermitian vector bundle; Hermitian line bundle; Hermitian metric on a complex vector bundle.  
A Hermitian metric on a complex (smooth or holomorphic) vector bundle E over a manifold M is a smoothly varying positive-definite Hermitian inner product on each fibre. In a local frame it is a smooth positive-definite Hermitian matrix function H, transforming as H'=g^†Hg when the frame is multiplied by g; it defines adjoints of bundle-valued forms, e.g. θ*_H of a Higgs field.

Built on: Vector bundle; Analytification.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [SmoothBundlesConnections §B2.2 Fibre metrics and the Hilbert space of square-integrable sections](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SmoothBundlesConnections) (wider); [SingularHermitianMetricsAndL2Methods §2.1 Singular metrics](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/SingularHermitianMetricsAndL2Methods).  
Status of the work: planned for SingularHermitianMetricsAndL2Methods, after §2.1.  
Needed by 11 papers (checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Hermitian metric (metrics on the analytic bundle underlying a Higgs bundle on a curve)
- [Nikhil Savale, Ming Xiao, *Kähler–Einstein Bergman metrics on pseudoconvex domains of dimension two*, Duke Mathematical Journal 174 (2025), no. 9](https://doi.org/10.1215/00127094-2024-0071): as Hermitian metric (domains in C², no factor of 2 in the coefficients)
- [Hokuto Konno, Jianfeng Lin, Anubhav Mukherjee, Juan Muñoz-Echániz, *On 4-dimensional Dehn twists and Milnor fibrations*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0006): as Hermitian line bundle (complex line bundles with unit circle bundles and transverse zero sets)
- [Yang Li, *Intermediate complex structure limit for Calabi-Yau metrics*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-024-01314-9): as Hermitian metric on a holomorphic line bundle and its Chern curvature (Hermitian metrics on holomorphic line bundles with their Chern curvature form; weights h=h_0e^(−2φ))
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as Hermitian line bundle (line bundles)
- [Hokuto Konno, *The homology of moduli spaces of 4-manifolds may be infinitely generated*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.26): as Hermitian vector bundle (general; Hermitian line bundles in particular)
- [Hans-Joachim Hein, Man-Chun Lee, Valentino Tosatti, *Collapsing immortal Kähler-Ricci flows*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10): as Hermitian metric (Hermitian metric on the tangent bundle (TX,J) of a complex manifold, i.e. a J-invariant Riemannian metric)
- [Nathaniel Sagman, Peter Smillie, *Unstable minimal surfaces in symmetric spaces of non-compact type*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.4): as Hermitian metric (holomorphic vector bundles over a closed Riemann surface)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Hermitian metric (line bundles over singular complex spaces, local weights |e|²=e^(−φ) locally bounded, curvature ω_KE)
- [Claudio Llosa Isenrich, Pierre Py, *Subgroups of hyperbolic groups, finiteness properties and complex hyperbolic lattices*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01223-3): as Hermitian metric (tangent bundle of a complex manifold, i.e. J-invariant Riemannian metric)
- [Ziyang Gao, Philipp Habegger, *Heights in families of abelian varieties and the Geometric Bogomolov Conjecture*, Annals of Mathematics 189 (2019), no. 2](https://annals.math.princeton.edu/2019/189-2/p03): as Hermitian metric (smooth metric on a complex line bundle)

### Perverse t-structure

Also: Perverse sheaf; Middle-perversity t-structure; Middle-perversity perverse sheaf.  
On a constructible derived category with a suitable coefficient ring, define middle perversity by H^j(i_S^*K)=0 for j>−dim S and H^j(i_S^!K)=0 for j<−dim S on a smooth stratification adapted to K. Over field coefficients, with ℓ invertible on the base in the étale setting, these agree with the support-dimension condition and its Verdier-dual condition; over a DVR such as Z_ℓ or C[[ℏ]], Verdier duality generally exchanges p and p+ rather than preserving this t-structure. The heart is the perverse-sheaf category, with its truncations and cohomology, and a local system on a smooth pure d-dimensional space is normalized by the shift [d].

Built on: Bounded constructible derived category; Exceptional inverse image; Algebraic stratification; Verdier dual.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [EtaleCohomologyFoundations §F.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (same); [MixedHodgeModulesAndIrregularHodgeTheory §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [GlobalShtukasAndFunctionFieldLanglands §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GlobalShtukasAndFunctionFieldLanglands) (wider); [GeometricSatakeAndFusion §1.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §1.3.  
Needed by 11 papers (checked and corrected):

- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Perverse t-structure (middle perversity on D^b_c(B,Q) of a complex variety)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Perverse sheaf (middle perversity with Q-coefficients on complex varieties and on stacks by descent)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Perverse sheaf (heart of the perverse t-structure in the regular-holonomic D-module model (degree-zero D-module t-structure), on stacks via smooth charts with relative-dimension shifts)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Perverse truncation (middle-perversity truncations and perverse cohomology of Rf_*Q); Perverse sheaf (rational middle-perversity perverse sheaves on complex varieties and DM stacks)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Perverse sheaf (complex analytic, coefficients C, C[[ℏ]], C((ℏ)); support and cosupport conditions along strata)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Perverse sheaf (rational coefficients on complex varieties; on stacks via smooth descent)
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Perverse sheaf (middle-perversity perverse sheaves on an abelian variety, Betti or ℓ-adic)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Perverse sheaf (middle perversity with dimension shifts and étale coefficients)
- [David Hansen, *Excursion operators and the stable Bernstein center*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Perverse sheaf (middle perversity; equivariant Satake setting)
- [Gebhard Böckle, Michael Harris, Chandrashekhar Khare, Jack A. Thorne, *Ĝ-local systems on smooth projective curves are potentially automorphic*, Acta Mathematica (2019)](https://www.maths.cam.ac.uk/person/jat58?page=2): as Perverse sheaf (middle perversity with field and integral ℓ-adic coefficients)
- [Johannes Anschütz, Ian Gleason, João Lourenço, Timo Richarz, *On the $p$-adic theory of local models*, Annals of Mathematics 204 (2026), no. 3](https://doi.org/10.4007/annals.2026.204.3.2): as Perverse sheaf (middle perversity on Schubert-stratified v-sheaves; t-structure on the equivariant Hecke category)

### Bounded constructible derived category

Also: Bounded constructible derived infinity category.  
D^b_cons(X,Λ) is the full subcategory of D(X_et,Λ) whose cohomology sheaves are constructible and vanish outside one finite interval; specify, for example, affine-local finite stratifications with locally constant finite-type stalks. Its stable enhancement is the corresponding full subcategory of the enhanced derived category when the constructible sheaves form a weak Serre class, as in the usual Noetherian-coefficient setting; arbitrary coefficient rings do not automatically give this stability. The bound is global on the object, in particular on a qcqs X, rather than a bound chosen independently on each test object.

Built on: Derived category; Constructible étale sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleCohomologyFoundations §F.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations); [MixedHodgeModulesAndIrregularHodgeTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [AdicCoefficientsAndComparisons §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisons); [DiamondEtaleCohomology §C7.14](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower); [EtaleCohomologyFoundations §F.4.5 Rational realization and finite-dimensional cohomology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §1.2.  
Needed by 10 papers (checked and corrected):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Bounded constructible derived ∞-category (finite coefficient rings, qcqs schemes, global cohomological bounds)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Constructible sheaf complex (algebraically constructible rational Betti complexes)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Constructible étale complex (étale complexes bounded with constructible cohomology on each quasicompact perfectoid test)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Constructible complex of finite Tor dimension (D_ctf: bounded constructible complexes with uniformly finite Tor amplitude)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Constructible ℓ-adic derived category (Qbar_ℓ-complexes on separated pfp perfect algebraic spaces via deperfection)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Constructible complex (complex-analytic constructibility along a Whitney stratification, coefficients C, C[[ℏ]], C((ℏ)))
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Constructible sheaf (constructible sheaves and complexes of Q-vector spaces in the analytic topology of complex varieties; stacks via smooth descent)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Bounded constructible derived category (D^b_c(B,Q): algebraically constructible complexes of Q-vector spaces in the classical topology of a complex variety)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Constructible derived category (algebraically constructible Q-complexes on X^an for complex varieties and smooth DM quotient stacks)
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Bounded constructible derived category (D^b_c(A,F) on an abelian variety, F=C or Q̄_ℓ)

### Derived Hom

For complexes M,N of modules, RHom_R(M,N) is the derived Hom complex, computed by a K-projective replacement of M or a K-injective replacement of N. On a ringed site, the analogous derived internal sheaf Hom is R𝓗om, and applying derived global sections gives the global derived Hom.

Built on: Derived category; Derived global sections.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EnhancedDerivedSheaves §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [EnhancedDerivedSheaves §E1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves) (same); [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DiamondEtaleCohomology §C3.9](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondEtaleCohomology) (narrower); [EnhancedDerivedSheaves §E5:abstract — Internal duals (internalDualLax)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EnhancedDerivedSheaves).  
Status of the work: planned for EnhancedDerivedSheaves, after §E1.4.  
Needed by 10 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Derived Hom (module and internal sheaf derived Hom in duality)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Derived internal Hom (tensor-right-adjoint internal Hom in D_et of small v-stacks)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Internal Hom (internal Hom in a closed symmetric monoidal infinity-category of motives)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Derived sheaf Hom (internal O_X-module derived sheaf Hom)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Derived internal Hom (internal étale Λ-sheaf Hom)
- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as Derived internal Hom (sheaf-valued derived internal Hom RHom_X in D(O_X-Mod))
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Derived internal Hom (sheaf-valued RHom over sheaves of algebras and algebroid stacks, enriched with monodromy)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Ext group of coherent complexes (Ext^i_X(E,F)=Hom_{D^b(X)}(E,F[i])=H^i RHom(E,F), graded Ext^• with Yoneda composition)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Derived sheaf Hom (internal O_X-module RHom)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Derived dual (derived dual RHom(E,O) of perfect complexes on algebraic stacks)

### Intersection number

For a proper d-dimensional scheme X over k and Cartier divisors D₁,…,D_d, their intersection number is the degree of c₁(O(D₁))⋯c₁(O(D_d))∩[X], equivalently the corresponding coefficient in the multivariable Euler-characteristic polynomial. In particular D·C=χ(C,O_C(D))−χ(C,O_C), and rational or real Cartier divisors are treated by multilinearity.

Built on: Chow group; Degree of a line bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [CyclotomicClassGroupsAndStickelberger §4.3 Shared abelian arithmetic and the modular residual extension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CyclotomicClassGroupsAndStickelberger) (same); [SchemeAndStackFoundations §5.9 Surfaces: the relative intersection pairing and the comparison with arithmetic surfaces](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [EtaleDualityAndPerverseSheaves §1.3 Chow classes and intersection degrees](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower); [SchemeAndStackFoundations §5.6 Intersection products on smooth varieties](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 10 papers (checked):

- [Olivier Benoist, *The period-index problem for real surfaces*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Intersection number (intersection of divisors on smooth projective surfaces, including K²)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Intersection number (relative Cartier-divisor/curve degrees over the actual residue field, and higher self-intersections)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Local intersection number (local Serre intersection multiplicity of complementary cycles)
- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Divisor–curve intersection number (degree of O(E) on a curve class β, i.e. ⟨c_1(O(E)),β⟩)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Intersection number (Cartier or Q-Cartier divisor with a proper integral curve)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Intersection number on a surface (curves and line bundles on surfaces: L·C, self-intersection C², L²)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Intersection number of a divisor with a curve (R-Cartier divisor with a proper curve mapping to X, via its normalization)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Intersection number (triple intersections D1·D2·D3 of Cartier divisors on projective threefolds (H³ via χ(O_X(tH))) and H·C=deg(H|_C))
- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Intersection multiplicity (local Serre Tor-formula multiplicity at a component of a proper intersection in a smooth variety); Intersection number (degree of products of complementary-codimension classes on a smooth projective d-fold, incl. products of first Chern classes); Coincidence multiplicity (degree of the intersection Γ_f·Γ_h of two graphs in X_k̄×X_k̄: coincidence, fixed- and periodic-point counts with multiplicity)
- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Intersection number (degree D·C of a Cartier divisor on an integral curve, extended ℝ-linearly)

### Refined Gysin map

For a regular closed embedding i:X↪Y of codimension c, the refined Gysin map assigns to every Y′→Y a pullback A_k(Y′)→A_{k−c}(X×_Y Y′) by deformation to the normal cone and the normal bundle. For a vector bundle it specializes to the zero-section intersection map, and this construction extends to the vector bundle stacks used in virtual intersection theory.

Built on: Chow group; Vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §5.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [VirtualFundamentalClass §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (wider); [VirtualFundamentalClassPartII §3.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (wider); [VirtualFundamentalClassPartII §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII) (narrower).  
Status of the work: planned for VirtualFundamentalClassPartII, after §4.2.  
Needed by 10 papers (checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Gysin map (zero sections and virtual bundle stacks)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Refined Gysin homomorphism (regular immersions and lci factorizations for stack Chow groups)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Gysin homomorphism (zero-section Gysin map inverse to vector-bundle flat pullback)
- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Refined Gysin map (zero-section Gysin map of vector bundles and vector bundle stacks)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Refined Gysin pullback (regular embeddings and vector-bundle zero sections, on DM stacks)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Gysin morphism (virtual/smooth Gysin pullback in Borel–Moore homology with Tate-twist correction, for Hall products)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Refined Gysin homomorphism (regular closed embeddings of complex schemes, rational Chow groups)
- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Gysin pullback along a Cartier divisor (Gysin pullback along an effective Cartier divisor (regular embedding of codimension one))
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Refined Gysin pullback (refined pullback along the zero section e of the universal Jacobian (regular embedding/lci), giving aj_A^*[e] supported on aj^{-1}(e))
- [János Kollár, Zhiyu Tian, *Stable maps of curves and algebraic equivalence of 1-cycles*, Duke Mathematical Journal 174 (2025), no. 5](https://doi.org/10.1215/00127094-2024-0045): as Cartier divisor intersection (codimension one: cycle-level intersection with an effective Cartier divisor (closed fibre over a DVR) not containing the cycle's components)

### Singular cohomology

Singular cohomology H*(X;R) is the cohomology of the complex of R-valued cochains on singular simplices, with the cup product and its cohomological grading. For a complex analytic stack one uses a classifying space or the realization of an atlas groupoid, retaining the stack rather than silently substituting its coarse space.

Built on: Deligne–Mumford stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicTopology §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower); [AlgebraicTopology §6.2 (compact supports)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicTopology) (narrower); [Orbifolds §Conventions 7 and 4.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/Orbifolds) (narrower).  
Status of the work: planned for Orbifolds, after §4.4.  
Needed by 10 papers (checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Singular cohomology (rational or coefficient-field cohomology of complex DM stacks)
- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Singular cohomology of a Deligne–Mumford stack (rational cohomology of proper complex DM stacks, also computable on the coarse space)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Cohomology of a Deligne–Mumford stack (rational cohomology of complex analytic DM stacks)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Singular cohomology (rational cohomology of complex points, including compact supports)
- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Betti cohomology (rational (or complex) cohomology of X^an, and rational cohomology of complex DM stacks via an analytic groupoid)
- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Rational cohomology and integration on the moduli space of stable curves (H^*(M̄_{g,n};Q) of a proper smooth DM stack, with integration against the orbifold fundamental class and pushforward along finite maps)
- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Singular cohomology of a complex variety (complex-coefficient cohomology and homology of X(C) with cup/cap products, proper pushforward, Künneth decomposition and ∫_X)
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Betti cohomology (H^m(X^an,C) of complex varieties, with pullback along resolutions)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Cohomology ring (rational singular cohomology of complex moduli spaces with cup product, pullbacks and integration)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Rational cohomology (rational cohomology of complex DM stacks (not Chen–Ruan), degree d meaning H^{2d})

### Bounded derived category of coherent sheaves

Also: D^b_coh(X); D^b Coh(X); D^b_coh,Z(X); Coherent complex; Coh(X); Bounded coherent complex; Derived coherent sheaf; D^b_coh.  
For a noetherian scheme X, D^b_coh(X) is the full triangulated subcategory of D(O_X-Mod) of complexes whose cohomology sheaves are coherent and vanish outside a finite range of degrees (boundedness is cohomological); D^b_coh,Z(X) requires the cohomology supported in a closed subset Z. For a quotient stack [A/G] one uses G-equivariant complexes, and for a derived scheme or stack complexes of O-modules with bounded cohomology, each coherent over the classical truncation; the category is usually taken with its dg or stable ∞-enhancement.

Built on: Coherent sheaf; Derived category of quasi-coherent complexes; Support of a sheaf; Equivariant coherent sheaf; Derived scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §2.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §2.18.  
Needed by 9 papers (checked):

- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as Bounded derived category of coherent sheaves (noetherian finite-dimensional scheme, with supports in Z)
- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as Bounded derived category of coherent sheaves (dg-enhanced, on quotient stacks and derived schemes, T-equivariant variant)
- [Jenia Tevelev, Sebastián Torres, *The BGMN conjecture via stable pairs*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0016): as Bounded derived category of coherent sheaves (triangulated D^b(Coh) of smooth projective varieties (Sym^i C, moduli space N); cohomological shifts)
- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Bounded derived category of coherent sheaves (smooth projective complex surfaces)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Derived category of coherent sheaves (dg category of bounded coherent complexes on quasi-smooth derived stacks; usual D^b Coh on smooth schemes)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Bounded derived category of coherent sheaves (D^b(X) of (nodal) Fano threefolds with its triangulated structure and dg enhancement)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Bounded derived category of coherent sheaves (smooth complex varieties)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Derived category of coherent sheaves (dg-enhanced bounded coherent category of quasi-smooth derived stacks by descent; usual D^b(Coh) for smooth schemes)
- [David Ben-Zvi, Harrison Chen, David Helm, David Nadler, *Coherent Springer theory and the categorical Deligne-Langlands correspondence*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01224-2): as Coherent complex (Noetherian derived stacks and formal completions; Dcoh(A) for Noetherian algebras)

### Cotangent line class

Also: Psi class; Descendant class.  
For a family of pointed nodal curves π:C→M with a marking s_i in the smooth locus, the cotangent line bundle is L_i=s_i*ω_{C/M} and its class is ψ_i=c₁(L_i). On a moduli space with maps or fields this uses its own universal source curve, before forgetting data and stabilizing.

Built on: Dualizing sheaf; First Chern class.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [StableReductionPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same); [GromovWittenTheory §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower); [GromovWittenTheory §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower).  
Status of the work: planned for StableReductionPartII, after §3.3.  
Needed by 9 papers (checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Cotangent line class (descendant classes on stable-map and NMSP stacks)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Cotangent line class (on M̄_{g,n} and on log stable-map moduli (descendants, distinguished from ancestors))
- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Psi class (psi_1 = c_1 of the cotangent line at the marking on M_{g,1} (smooth curves), in H^2(M_{g,1};Q), pure of weight 2)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Cotangent line class (descendant classes psi_i on stable-map moduli (not ancestor classes))
- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Psi class (ψ_i=c_1(L_i) on M̄_{g,n})
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Psi class (ψ_i=c_1(x_i^*ω_π) on M̄_{g,n})
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Cotangent line class (psi classes on genus-zero stable-map stacks, for descendant insertions)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Psi class (ψ_i=c₁(s_i^*ω_π) on quasimap moduli, not the ancestor class)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Cotangent line class (ψ_i=c_1(x_i^*ω_π) on M̄_{g,n})

### Finite locally constant étale sheaf

Also: finite lisse F_p-sheaf; locally constant finite-rank étale sheaf.  
Use locally constant of finite type to mean a sheaf of Λ-modules which on an étale covering is constant with finitely generated Λ-module values; if finite means finite underlying set, impose that separately. The dualizable local systems have finite projective local values, while requiring finite free local values is a stronger convention; over a field these are exactly finite-dimensional values. Lisse Q_l or Qbar_l systems with their adic topology are defined through adic/pro-étale coefficient theory, and are not in general ordinary locally constant sheaves for the discrete étale coefficient ring.

Built on: Small étale site of a rigid-analytic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [EtaleCohomologyFoundations §F.0.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (wider); [EtaleCohomologyFoundations §F.4.5 Rational realization and finite-dimensional cohomology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Status of the work: defined in EtaleCohomologyFoundations §F.0.1.  
Needed by 9 papers (checked and corrected):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Finite étale local system (finite-rank F_p local systems on rigid spaces)
- [Benjamin Bakker, Jacob Tsimerman, *p-torsion monodromy representations of elliptic curves over geometric function fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p02): as Torsion local system (rank-two F_p local system E[p], and its complex topological realization)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Locally constant sheaf (finite-rank rational Betti local systems); Etale local system (lisse finite-rank Q_l or Q_lbar systems)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Local system (finite-monodromy complex or Q_lbar local systems from root-of-unity torsors)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Locally constant sheaf (locally constant Λ-sheaves, with finite-type stalks for constructible local systems)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Local system (finite-rank local systems of Q-vector spaces in the classical topology of a complex variety)
- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Locally constant sheaf (locally constant sheaves in the étale (or analytic) topology, with the finite locally constant case)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Local system (topological local systems of finite-dimensional Q- or C-vector spaces on strata of X^an)
- [Ariyan Javanpeykar, Thomas Krämer, Christian Lehn, Marco Maculan, *The monodromy of families of subvarieties on abelian varieties*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0053): as Étale ℓ-adic local system (lisse Q̄_ℓ-sheaves, i.e. continuous finite-dimensional Q̄_ℓ-representations of π₁^ét; rank-one L_χ)

### Formal completion along a closed subscheme

Also: Formal completion; X_{/Z}; Formal completion of a derived stack; Formal neighbourhood; X^∧_Z.  
For a scheme X and a quasi-coherent ideal sheaf I of finite type, its formal completion along V(I) has underlying space V(I) and topological structure sheaf lim_n (O_X/I^(n+1)) restricted to V(I), with the inverse-limit topology. The completed module sheaf is lim_n (M/I^(n+1)M) on the same support. For a group scheme whose identity section is closed, completion along that section inherits the group operations in formal schemes.

Built on: Formal scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AdicSpacesPartIII §F0.5 completion along a closed subset](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIII) (narrower); [SchemeAndStackFoundations §4.8 Formal completion and coherent formal modules](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DiamondsAndVStacksPartII §D9.8 Formal neighbourhoods of locally closed subsets of the reduction, open when constructible](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacksPartII) (narrower).  
Status of the work: planned for AdicSpacesPartIII, after §F0.5.  
Needed by 9 papers (checked and corrected):

- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Formal completion (completion of a formal scheme along a closed subscheme; its generic fibre realizes the closed tube)
- [David Ben-Zvi, Harrison Chen, David Helm, David Nadler, *Coherent Springer theory and the categorical Deligne-Langlands correspondence*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01224-2): as Formal completion (completion of g along the nilpotent cone; Coh(N̂)=Coh_N(g))
- [Guido Kings, Johannes Sprang, *Eisenstein–Kronecker classes, integrality of critical values of Hecke L-functions and p-adic interpolation*, Annals of Mathematics 202 (2025), no. 1](https://doi.org/10.4007/annals.2025.202.1.1): as Formal completion (completion of an abelian scheme along zero)
- [Christophe Breuil, Eugen Hellmann, Benjamin Schraen, *A local model for the trianguline variety and applications*, Publications Mathématiques de l'IHÉS (2019)](https://pmihes.centre-mersenne.org/volume/PMIHES_2019__130_/): as Formal completion at a point (completion of a scheme or rigid analytic space at a closed point)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Formal completion (p-adic completion over W(k), including the bundle and connection)
- [Laurent Fargues and Peter Scholze, *Geometrization of the local Langlands correspondence*, arXiv:2102.13459](https://arxiv.org/abs/2102.13459): as Formal completion (completion of an analytic structure sheaf along a divisor)
- [Stéphane Bijakowski, Vincent Pilloni, Benoît Stroh, *Classicité de formes modulaires surconvergentes*, Annals of Mathematics 183 (2016), no. 3](https://annals.math.princeton.edu/2016/183-3/p05): as Formal completion (completion of the Iwahori-level integral model along its special fiber)
- [Vincent Pilloni, *Higher coherent cohomology and p-adic modular forms of singular weights*, Duke Mathematical Journal (2020)](https://projecteuclid.org/journals/duke-mathematical-journal/volume-169/issue-9/Higher-coherent-cohomology-and-p--adic-modular-forms-of/10.1215/00127094-2019-0075.full): as Formal completion (completion of toroidal charts along boundary strata)
- [Ian Gleason, João Lourenço, *Tubular neighborhoods of local models*, Duke Mathematical Journal 173 (2024), no. 4](https://doi.org/10.1215/00127094-2023-0028): as Formal neighborhood in a prekimberlite (v-sheaf version: formal neighbourhood X^_{/S} in a prekimberlite X of a (locally) closed subset S of an étale U→X^red)

### Log pair

In the broad pair convention, a pair (X,Δ) consists of a normal integral locally noetherian scheme admitting a canonical divisor and a real Weil divisor Δ; effective pairs have Δ≥0. For a log pair in discrepancy theory require K_X+Δ to be R-Cartier. The standard word boundary additionally means coefficients in [0,1], while the broader effective-boundary convention omits the upper bound and subpairs permit negative coefficients.

Built on: Canonical divisor; Real Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a Discrepancies of pairs, klt and lc pairs, and the non-klt locus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower); [LogCalabiYauPairs §2.2 Divisorial valuations and discrepancies](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [JetSchemesAndArcSpaces §7.4 Discrepancies of pairs; Mather and Mather–Jacobian discrepancies](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JetSchemesAndArcSpaces) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §6.1 Discrepancies of pairs, klt and lc pairs, and the non-klt locus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 9 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Log pair (effective R-Weil boundaries on normal excellent schemes; Cartierness imposed for singularity predicates)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Log pair (effective rational boundaries with Q-Cartier log canonical divisor)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Log pair (excellent finite-dimensional normal schemes with dualizing complex and effective Q-boundary)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Log pair (normal varieties with effective R-boundary and R-Cartier K_X+Δ)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Log pair (normal varieties, effective Q-boundary, K_X+Δ Q-Cartier)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Log pair (pairs (X,a) of a normal Q-Gorenstein variety and an ℝ-ideal; (X,D) via a=O_X(−ℓD)^{1/ℓ})
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Log pair (normal variety with Q-divisor Δ and K_X+Δ Q-Cartier; Δ≥0 for klt/lc)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Log pair (sub-pairs and pairs (X,B) on normal quasi-projective varieties with K_X+B Q-Cartier; boundary = effective B, no upper bound on coefficients)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Log pair (normal variety with effective Q-Weil divisor Δ and K_X+Δ Q-Cartier)

### Étale cohomology

For a scheme or rigid-analytic space X and an abelian sheaf F on its small étale site, étale cohomology is H^i_et(X,F)=H^iRΓ(X_et,F). Geometric étale cohomology is this construction after base change to an algebraic closure, or a completed algebraic closure in the rigid setting, with coefficients pulled back from X.

Built on: Derived global sections; Small étale site of a rigid-analytic space.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (three readings). Places: [ClassicalAdicEtaleCohomology §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ClassicalAdicEtaleCohomology) (narrower); [GaloisActionOnEtaleCohomology §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GaloisActionOnEtaleCohomology) (narrower); [EtaleCohomologyFoundations §F.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [DeligneWeightsAndPurity §8.24](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DeligneWeightsAndPurity) (narrower); [DiamondsAndVStacks §D0.18](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [SchemeAndStackFoundations §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations).  
Status of the work: defined in SchemeAndStackFoundations §2.1.  
Needed by 9 papers (checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Étale cohomology (étale cohomology of schemes with torsion coefficients)
- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Geometric étale cohomology (geometric cohomology of rigid spaces)
- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Étale cohomology (qcqs schemes, enhanced derived sections with torsion coefficients)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as ℓ-adic cohomology (continuous Q_ell cohomology of finite-type DM stacks via derived inverse limits and descent)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Etale cohomology (rational l-adic coefficients, compact supports and geometric Galois action)
- [Olivier Schiffmann, *Indecomposable vector bundles and stable Higgs bundles over smooth projective curves*, Annals of Mathematics 183 (2016), no. 1](https://annals.math.princeton.edu/2016/183-1/p06): as ℓ-adic cohomology (rational l-adic cohomology, especially H^1 of a geometric curve)
- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Geometric ℓ-adic cohomology (geometric Q_lbar cohomology with Galois descent action)
- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Étale cohomology with coefficients in the multiplicative group (H^n_ét(X_S,G_m) for X_S=X×_k S with S local Artinian with residue field k, and restriction to X)
- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as ℓ-adic cohomology (rational ℓ-adic cohomology H^j(X_k̄,Q_ℓ) of smooth projective varieties, with the set G(X) of nonvanishing degrees); Cohomological pullback (contravariant functoriality f^* of rational ℓ-adic cohomology of geometric fibres)

### Direct image with proper support

Also: Exceptional pushforward; Shriek pushforward; Derived direct image with proper support; Exceptional direct image.  
In a sheaf or motivic six-operation theory, f_! is the covariant functor with proper supports: it agrees with f_* for proper maps and with extension by zero for open immersions. For a factorization f=p∘j with j open and p proper, set f_!=p_*j_! in the derived theory and use the canonical independence and descent identifications; in theories using partial compactifications the construction also uses quasicompact pieces and descent.

Built on: Derived direct image; Extension by zero.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EtaleCohomologyFoundations §0.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [DiamondSixOperations §S2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondSixOperations) (narrower); [MotivesAndAlgebraicCyclesPartII §8.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §1.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [EtaleCohomologyFoundations §F.4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [AdicCoefficientsAndComparisons §L2/scheme-support-extension](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisons) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §5.1.  
Needed by 8 papers (checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Proper-support direct image (compactifiable, locally finite-dimensional maps representable in locally spatial diamonds)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Exceptional pushforward (admissible maps of Berkovich motivic coefficient categories)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Direct image with proper support (separated finite-type scheme maps and étale coefficients)
- [Meinolf Geck, *Green functions and Glauberman degree-divisibility*, Annals of Mathematics 192 (2020), no. 1](https://doi.org/10.4007/annals.2020.192.1.4): as Direct image with proper support (constructible Q̄_ℓ-complexes)
- [Tony Feng, Appendix A jointly with Gus Lonergan, *Smith theory and cyclic base change functoriality*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34): as Exceptional direct image (étale f_! for finite-type morphisms, stacks and bounded ind-objects)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Exceptional direct image (Rf_! and f^! for finite-type maps; Hodge-theoretic f_! on quotient stacks via free-action approximations)
- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Proper-support direct image (Rf_! for separated finite-type maps of varieties, ℓ-adic coefficients, including an equivariant version)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Exceptional direct image (Rf_! and its right adjoint f^! for finite-type maps of complex varieties and quotient stacks; Hodge-module version by approximation)

### Nef divisor

A real Cartier divisor D on X is nef over S if D·C≥0 for every integral curve C contracted by X→S and proper over its residue field. Absolute nefness uses the structural morphism to the base field.

Built on: Real Cartier divisor; Intersection number.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (three readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same); [ComplexComparisonPartII §C5.4f](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: defined in AlgebraicModuliForArithmeticGeometryPartII §1.5.  
Needed by 8 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Nef divisor (real divisors tested on curves proper over closed base points)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Nef divisor (relative Q-Cartier divisors)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Nef line bundle (relative line-bundle version on proper schemes); Nef divisor (relative Q-Cartier divisor)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Relatively nef divisor (relatively nef Q-Cartier divisors over a projective morphism)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Nef divisor (absolute nef R-Cartier divisors on proper varieties)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Nef divisor (absolute Q- or R-Cartier divisors on projective varieties)
- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Nef line bundle (nef holomorphic line bundles on compact Kähler, possibly non-projective, manifolds: c_1(L) in the closure of the Kähler cone)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Nef divisor (rational line-bundle classes nef relative to an affine curve base (tested on proper curves); also anti-nef)

### Proper morphism of algebraic stacks

Also: Proper algebraic stack.  
A morphism of algebraic stacks is proper if it is separated, of finite type, and universally closed. An algebraic stack proper over a base means that its structural morphism has these properties; projectivity of a coarse space is a separate assertion.

Built on: Separated algebraic stack; Finite-type morphism of algebraic stacks.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §1.20 Inertia, the setoid criterion, properties of morphisms and presentations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.9 Separation and properness](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Needed by 8 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Proper algebraic stack (proper stable-surface moduli stacks)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Proper morphism of algebraic spaces (algebraic spaces)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Proper morphism (algebraic spaces)
- [Davesh Maulik, Dhruv Ranganathan, *Logarithmic Donaldson–Thomas theory*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.1): as Proper algebraic stack (proper algebraic stacks over C (finite type, separated, universally closed))
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Proper morphism of an algebraic stack (general, representability not imposed)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Proper algebraic stack (algebraic stacks proper over Spec C)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Proper morphism of stacks (proper morphisms of DM stacks, not necessarily representable (e.g. forgetting an r-spin root))
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Proper algebraic stack (DM stacks proper over Spec k or over the base curve S)

### Relative Picard functor

For X→S, the relative Picard functor Pic_{X/S} is the fppf sheafification of T↦Pic(X×_S T)/Pic(T). When representable, its identity component parametrizes line bundles algebraically equivalent to zero in the standard proper setting.

Built on: Invertible sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AlgebraicModuliForArithmeticGeometry §7.6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [JacobianChallenge §D.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower); [ComplexComparisonPartII §C3.2f.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [JacobianChallengePartII §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallengePartII) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometry, after §7.6.1.  
Needed by 8 papers (checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Picard functor (Picard functors of curves and abelian varieties)
- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Relative Picard space (representable relative Picard sheaf; identity and torsion components)
- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Degree component of the Picard scheme (degree-d component Pic^d of a genus-one curve over a field)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Relative Picard group (the group Pic(V)/f*Pic(W) of a projective morphism of formal schemes, used as a lattice with its real span)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Relative Picard sheaf (étale sheafification of T↦Pic(X×_S T); sections encode a chosen ruling without a global line bundle)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Picard functor (fppf relative Picard functor of an abelian scheme over B; its identity component Pic^0 gives the dual)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Universal Jacobian (universal Jacobian J_{g,n}→M̄_{g,n}: multidegree-zero line bundles on the universal stable curve, rigidified along x_1, with zero section e)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Relative Picard functor (relative Picard functor of the spectral curve family and its diamond)

### Stable pointed curve

Over a field k, a stable n-pointed curve is a proper geometrically connected nodal curve with n ordered distinct smooth markings whose geometric automorphism group is finite. Equivalently, on each normalized irreducible component of the geometric curve, 2h−2+m>0, where m counts markings and node branches, including both branches of a self-node. A family is proper, flat and finitely presented, with disjoint sections in the relative smooth locus and stable geometric fibres.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [StableReduction §3.3 Pointed prestable families and pointed stability](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §3.2 Semistable and stable families](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [SchemeAndStackFoundations §4.15 The moduli stack of stable pointed curves](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 8 papers (checked and corrected):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Stable curve (ordinary stable curves underlying GW theory)
- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Stable pointed curve (ordered markings and stable (g,n))
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Stable pointed curve (stable genus g curves with n ordered markings)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Stable curve (general, families with 2g−2+n>0)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Stable curve (unpointed and pointed stable curves of genus g≥2 over algebraically closed fields, and families)
- [Bertrand Eynard, Elba Garcia-Failde, Alessandro Giacchetto, Paolo Gregori, Danilo Lewanski, *Resurgent large genus asymptotics of intersection numbers*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10037): as Stable curve (complex stable n-pointed curves of genus g, 2g−2+n>0, and their families)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Stable curve (families of n-pointed stable genus-g curves, with the ample log-canonical and special-points characterizations)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Stable pointed curve (general: stable n-pointed genus-g curves and families with stable geometric fibres)

### Chow ring

For a smooth pure d-dimensional scheme or algebraic stack admitting intersection theory, its Chow ring has A^i(X)=A_{d-i}(X), with multiplication given by refined intersection along the diagonal. Stack versions use the corresponding intersection-theoretic Chow groups, with rational coefficients when stipulated.

Built on: Chow group; Refined Gysin map; Chow exterior product.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §5.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations); [VirtualFundamentalClassPartII §5.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClassPartII); [EquivariantIntersectionTheory §2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §5.6.  
Needed by 7 papers (checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Chow ring (rational Chow rings of smooth algebraic stacks)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Chow ring (rational Chow rings of smooth DM stacks; dimension grading for singular spaces); Intersection product (intersection product via the diagonal and pullback via graphs on smooth DM stacks)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Chow ring with rational coefficients (smooth separated finite-type DM stacks with Q-coefficients (Mumford, Vistoli, Edidin–Graham))
- [János Kollár, Claire Voisin, *Flat pushforwards of Chern classes and the smoothability of cycles below the middle dimension*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.7): as Intersection product (intersection product on the integral Chow ring of a smooth variety (moving lemma with Serre multiplicities, or diagonal Gysin map))
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Chow ring of a smooth Deligne–Mumford stack (rational Chow rings of smooth DM stacks (Vistoli), with pullbacks and proper pushforward)
- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Intersection product (intersection product CH^i×CH^j→CH^{i+j} on smooth varieties over a field, via proper intersections and moving)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Intersection product (intersection product CH^i×CH^j→CH^{i+j} on smooth varieties via diagonal refined pullback); Chow ring with finite coefficients (mod-p Chow ring Ch^*=CH^*/p of smooth varieties, with products, pullbacks and projective pushforwards)

### Degree of a line bundle

Also: Degree of a line bundle on a curve; deg(L|_C).  
For a proper curve C over a field, the degree of a line bundle L is χ(C,L)−χ(C,O_C), equivalently its divisor degree on smooth curves. On a tame twisted curve generically a scheme, deg L is the rational number deg(M)/m whenever L^m descends to a line bundle M on the coarse curve, for a sufficiently divisible positive m.

Built on: Invertible sheaf; Twisted curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [RelativeJacobiansAndIntegralCurveModels §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RelativeJacobiansAndIntegralCurveModels) (narrower); [VectorBundlesAndIsocrystals §Picard group of the geometric curve](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VectorBundlesAndIsocrystals) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §3.3.  
Needed by 7 papers (checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Degree of a line bundle (rational degrees on twisted curves)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Degree of a coherent sheaf (coherent sheaves on smooth projective curves: deg F=χ(F)−rk(F)(1−g))
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Degree of a coherent sheaf (rank-one torsion-free sheaves on integral projective curves and vector bundles: deg F=χ(F)−rk(F)χ(O_C))
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Multidegree of a line bundle (multidegree: degrees of L on the irreducible (normalised) components of a nodal curve, a vector in Z^{V(Γ)})
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Degree of a line bundle (projective nodal curves, summed over normalized components; componentwise positivity)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Degree of a vector bundle (deg E=deg det E for vector bundles on a smooth proper curve, and slope)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Degree of a line bundle (curves in a resolution, via normalization)

### Pro-étale morphism of perfectoid spaces

Also: Pro-étale morphism.  
A morphism of perfectoid spaces is affinoid pro-etale if it is presented as an inverse limit of affinoid etale morphisms over an affinoid target, with the source affinoid algebra obtained by the corresponding completed direct limit. A morphism is pro-etale when locally on source and target it is affinoid pro-etale. The limit includes the adic topology and integral subrings, not merely a limit of underlying topological spaces.

Built on: Perfectoid space; Étale morphism of rigid-analytic spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PerfectoidSpaces §P6.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [PerfectoidSpaces §P6.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [AdicEtaleGeometry §A1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (narrower).  
Status of the work: defined in PerfectoidSpaces §P6.6.  
Needed by 7 papers (checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Pro-étale morphism (pro-etale morphisms between perfectoid spaces)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Pro-étale morphism of perfectoid spaces (general)
- [David Hansen, Tasho Kaletha, Jared Weinstein, *On the Kottwitz conjecture for local shtuka spaces*, Forum of Mathematics, Pi (2022)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/10698C1D3340FD1019F9361A62AAEA70): as Pro-étale morphism of perfectoid spaces (morphism of perfectoid spaces)
- [Sean Howe, Christian Klevdal, *Admissible pairs and p-adic Hodge structures II: the bi-analytic Ax-Lindemann theorem*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/244-2): as Pro-étale morphism (perfectoid morphism admitting local affinoid inverse-limit presentations)
- [Kiran S. Kedlaya and Ruochuan Liu, *Relative p-adic Hodge theory: foundations*, Astérisque 371 (2015)](https://arxiv.org/abs/1301.0792): as Pro-étale morphism of analytic pro-objects (morphism of analytic pro-objects with eventually finite etale surjective transitions)
- [Mark Kisin, Georgios Pappas, Rong Zhou, *Integral models of Shimura varieties with parahoric level structure, II*, Forum of Mathematics, Pi (2026)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/D7BB6DF57326F5ED06ABCA47A3819432): as Pro-étale morphism (perfectoid-space pro-etale morphisms)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Pro-étale morphism (general)

### Special point of a Shimura variety

Also: CM point; Special point.  
A point represented by (h,g) in a Shimura quotient is special if h factors through a Q-torus in G. Equivalently its Mumford–Tate group is a torus; under a Hodge embedding this is the complex-multiplication condition.

Built on: Complex multiplication of an abelian variety; Mumford–Tate group; Shimura datum.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [ShimuraVarieties §P.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraVarieties) (same); [AdelicImagesAndModularCurves §5.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdelicImagesAndModularCurves) (narrower); [GrossZagierAndArithmeticHeights §0a.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GrossZagierAndArithmeticHeights) (narrower).  
Status of the work: defined in ShimuraVarieties §P.1.  
Needed by 7 papers (checked):

- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Special point (torus points used in canonical-model reciprocity)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Special point (Hodge-type special points and CM lifts)
- [Jennifer S. Balakrishnan, Netan Dogra, J. Steffen Müller, Jan Tuitman and Jan Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019)](https://arxiv.org/abs/1711.05846): as CM point (noncuspidal point on a modular curve)
- [W. Duke, Ö. Imamoḡlu, Á. Tóth, *Geometric invariants for real quadratic fields*, Annals of Mathematics 184 (2016), no. 3](https://annals.math.princeton.edu/2016/184-3/p08): as Complex multiplication point (imaginary quadratic ideal-class points on the modular curve)
- [Ilya Khayutin, *Joint equidistribution of CM points*, Annals of Mathematics 189 (2019), no. 1](https://annals.math.princeton.edu/2019/189-1/p04): as CM point (imaginary quadratic torus points on quaternionic Shimura curves)
- [Yingkun Li, *Algebraicity of higher Green functions at a CM point*, Inventiones Mathematicae (2023)](https://link.springer.com/journal/222/volumes-and-issues/234-1): as CM point (oriented imaginary quadratic points on the level-one modular curve)
- [Xinyi Yuan, Shou-Wu Zhang, *On the averaged Colmez conjecture*, Annals of Mathematics 187 (2018), no. 2](https://annals.math.princeton.edu/2018/187-2/p04): as CM point on a Shimura curve (quaternionic Shimura curve and tower; torus point fixed by E^times)

### Cone of curves

For a proper morphism X→S, the closed cone of curves NĒ(X/S) is the closure in N₁(X/S) of the cone generated by integral curves contracted over S. An extremal ray is a one-dimensional face of this cone, and divisor inequalities cut out its corresponding half-cones.

Built on: Numerical equivalence.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §1.5.  
Needed by 6 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Cone of curves (closed relative cone and its extremal rays)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Mori cone (relative closed Mori cone and its extremal rays)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Relative cone of curves (relative cone over X^can for formal schemes, as the monoid of integral effective classes; companion nef, effective and movable cones)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Cone of curves (absolute closed cone NE(X) (pseudo-effective cone of curves))
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Cone of curves (absolute closed cone NE(X)-bar of a projective variety, with N_1(X), N^1(X) and D·C); Extremal ray (extremal rays of NE(X)-bar, D-negative rays and supporting nef divisors H_R)
- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Mori cone (absolute closed cone NE(X)-bar of a projective variety, and the unclosed cone NE(X)); Extremal ray (extremal rays of NE(X)-bar of a smooth Fano 4-fold, their contractions, types and sign conditions D·R>0)

### Dualizing complex

A dualizing complex on a Noetherian scheme is a complex with bounded coherent cohomology and locally finite injective dimension for which O_X→RHom_X(D,D) is an isomorphism. Over a local ring R, the normalization RHom_R(k,D)≃k[0] fixes the shift, and the normalized complex is unique up to isomorphism. On a general scheme, normalization of local shifts does not eliminate tensoring by a line bundle; a chosen relative object such as f!D_S specifies additional global data.

Built on: Derived category; Derived Hom; Coherent sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [SchemeAndStackFoundations §2.21 Dualising complexes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 6 papers (checked and corrected):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Dualizing complex (normalized dualizing complexes on excellent schemes)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Dualizing complex (normalized over a field or a mixed-characteristic DVR)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Dualizing complex (general)
- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as Dualizing complex (on a noetherian finite-dimensional scheme; no normalization fixed)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Dualizing complex (noetherian schemes, with stability under g^! (applied on W_nX))
- [Robert Friedman, Radu Laza, *Higher Du Bois and higher rational singularities*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0051): as Dualizing complex (normalized ω_X^•=f^!C for complex varieties)

### Exceptional locus of a birational map

Also: Exceptional set; Ex(φ); Exceptional locus.  
For a birational map φ:X⇢Y of varieties, Ex(φ) is the complement in X of the union of the open subsets on which φ is defined and restricts to an open immersion into Y; it contains the indeterminacy locus and is closed, and φ restricts to an isomorphism X∖Ex(φ)≅Y∖Ex(φ^{-1}). For a proper birational morphism it is the usual exceptional locus, where the morphism is not a local isomorphism.

Built on: Birational map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for SchemeAndStackFoundations, after §4.11.  
Needed by 6 papers (checked):

- [Hsueh-Yung Lin, Evgeny Shinder, *Motivic invariants of birational maps*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.6): as Exceptional locus (general birational maps)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Exceptional divisor (exceptional prime divisors of a proper birational morphism and the reduced exceptional divisor Ex(μ))
- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Exceptional divisor (exceptional curve E=π^{-1}(p)≅P^1 of the blowup of a smooth surface at a closed point, with its Cartier divisor structure)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Exceptional divisor (prime divisors whose image under a proper birational morphism to a normal variety has codimension ≥2; divisors exceptional over X)
- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as Exceptional locus (resolutions with finite singular set, compact exceptional locus)
- [Gabor Szekelyhidi, *Singular Kähler-Einstein metrics and RCD spaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10015): as Exceptional divisor (resolution of a singular Kähler space, contained over X∖X_reg)

### Log canonical pair

Also: Lc pair.  
An effective pair (X,Δ) with K_X+Δ R-Cartier is log canonical if A(E,X,Δ)≥0 for every prime divisor over X. Testing divisors on X already forces every boundary coefficient to be at most one.

Built on: Log pair; Log discrepancy.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogCalabiYauPairs §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower); [AlgebraicModuliForArithmeticGeometryPartII §6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §2.3.  
Needed by 6 papers (checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Log canonical pair (effective R-boundaries with nonnegative log discrepancies)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Log canonical pair (normal pairs with boundary Δ and Q-Cartier K_X+Δ)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Log canonical pair (effective Q-boundaries, all discrepancies ≥ −1)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Log canonical pair (R-boundaries, discrepancies ≥ −1, checked on one log resolution)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Log canonical pair (effective Q-pairs on complex varieties, discrepancies ≥−1)
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Log canonical pair (Q-pairs with nonnegative divisorial log discrepancies)

### Nearby cycle

Also: Nearby cycles.  
For a holomorphic f:X→C on a complex analytic space and a constructible complex K, let j:X*→f⁻¹(Δ), i:X_0→f⁻¹(Δ), and p:X̃*→X* be the pullback of the universal cover of Δ*. The unshifted functors are Rψ_fK=i*R(jp)_*p*j*K, with deck-transformation monodromy, and Rφ_fK=Cone(i*K→Rψ_fK). Their shifts Rψ_f[−1] and Rφ_f[−1] are the perverse-normalized functors; regular holonomic D-module counterparts are described by the corresponding V-filtration pieces.

Built on: Bounded constructible derived category; Kashiwara–Malgrange filtration; Perverse sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [MixedHodgeModulesAndIrregularHodgeTheory §1.4 Betti nearby and vanishing cycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [LefschetzPencilsAndVanishingCycles §0.5 `RΨ`, `RΦ`, the vanishing triangle and Milnor fibres](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LefschetzPencilsAndVanishingCycles) (narrower); [MotivesAndAlgebraicCyclesPartII §11.1 Motivic nearby cycles](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCyclesPartII) (narrower); [MixedHodgeModulesAndIrregularHodgeTheory §4.2 The rational Kashiwara–Malgrange filtration](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower).  
Status of the work: planned for MixedHodgeModulesAndIrregularHodgeTheory, after §1.4.  
Needed by 6 papers (checked and corrected):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Nearby cycle (topological nearby and vanishing cycles, with corresponding filtered D-module functors)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Nearby cycles (étale geometric nearby cycles over a strict henselian trait, retaining Galois action); Vanishing cycles (unshifted vanishing cycles Cone(i^*F→RΨF))
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Motivic nearby cycles (motivic geometric-generic-fiber specialization, defined by a compatible-root augmentation)
- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Vanishing cycles functor (vanishing-cycle functor φ_f of a function on a complex algebraic stack, and its stalk at a point)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Nearby cycle (holomorphic function on a complex manifold/analytic space, exponential cover model, with deck-transformation monodromy); Vanishing cycle (perverse-normalized vanishing cycles φ_f of C_U[dim U] with monodromy T_f)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Nearby and vanishing cycles (ψ_f and φ_f with perverse shifts and monodromy; relative monodromy filtration for Hodge modules)

### Representable morphism of stacks

A morphism X→Y of stacks is representable by algebraic spaces if X×_Y T is an algebraic space for every scheme T→Y. It is representable by schemes if all those base changes are schemes, a stronger requirement.

Built on: Fiber product of stacks.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [SchemeAndStackFoundations §1.19 Representable morphisms, algebraic stacks and Deligne–Mumford stacks](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [DiamondsAndVStacks §Maps representable in diamonds and in (locally) spatial diamonds.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (same).  
Status of the work: planned for SchemeAndStackFoundations, after §1.19.  
Needed by 6 papers (checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Representable morphism (both algebraic-space and scheme representability)
- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Representable morphism (diagonals and atlases of pointed-curve moduli)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Morphism representable in locally spatial diamonds (representability in locally spatial diamonds; spatial variant for affinoid tests)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Representable morphism of stacks (representable by algebraic spaces; separatedness, étaleness and open immersions tested after base change from schemes)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Representable morphism (representable by algebraic spaces, and the stronger representability by schemes)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Representable morphism of stacks (representability by schemes (diagonals and atlases of DM stacks))

### Tate twist

Also: Tate sheaf; Q_ℓ(1); Twist by Q(1).  
Where ℓ is invertible, Z_ℓ(1)=lim_n μ_{ℓ^n}; for a chosen coefficient ring Λ, set Λ(1)=Λ⊗_{Z_ℓ}Z_ℓ(1) and F(n)=F⊗_ΛΛ(1)^{⊗n}, using dual tensor powers for n<0. Over F_q geometric Frobenius acts on Λ(1) by q⁻¹, lowering weights by two; a half twist in the corresponding Weil category additionally chooses a square root of q. In Hodge theory Q(n)=(2πi)^nQ has type (−n,−n) and weight −2n.

Built on: Frobenius weight.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (four readings). Places: [EtaleCohomologyFoundations §F.0.3 Finite Tate twists on the canonical roots-of-unity sheaf](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [EtaleCohomologyFoundations §F.4.2 Classical realization and finite-level cohomology limits](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower); [HodgeStructures §Blocking — the Tate structure `ℤ(m)`.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/Completed/HodgeStructures); [KloostermanSheavesAndBesselIsocrystals §Half twists and normalized traces.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/KloostermanSheavesAndBesselIsocrystals) (narrower); [MotivesAndAlgebraicCycles §4.4 Suslin complexes and effective Tate complexes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivesAndAlgebraicCycles) (narrower).  
Status of the work: planned for MotivesAndAlgebraicCyclesPartII, after §10.1.  
Needed by 6 papers (checked and corrected):

- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Tate twist (ℓ-adic, with a fixed square root k(1/2))
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Tate twist (Hodge-theoretic Q(r) of weight −2r and type (−r,−r))
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Tate object (reduced motive of G_m in DA^ét(S,Q), equal to Q(1)[1])
- [Junyi Xie, *Numerical spectrums control cohomological spectrums*, Duke Mathematical Journal 175 (2026), no. 14](https://doi.org/10.1215/00127094-2025-0080): as Tate twist (ℓ-adic Tate twist Q_ℓ(i) and twisted cohomology H^j(X,Q_ℓ)(i))
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Tate motive (reduced summand T{1}=R(1)[2] of M(P¹) in DM^eff(k;R); twists T{n} after inversion)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Tate twist (p-adic cyclotomic twist K(1)=Z_p(1)⊗K and twisting of vector bundles over a p-adic field)

### Torsor

For a sheaf of groups G on a site, a G-torsor is a sheaf P with a G-action that locally on the site is equivariantly isomorphic to G acting on itself by translation. Equivalently P is locally nonempty and G×P→P×P, (g,p)↦(gp,p), is an isomorphism; for group schemes the topology, here fppf, is part of the specification.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [DiamondsAndVStacks §D3.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Needed by 6 papers (not checked):

- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Torsor (fppf torsors under group schemes, especially GL_r)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Principal bundle (algebraic G-bundles and pro-etale G(Q_p)-torsors)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Principal bundle (holomorphic principal G-bundles over complex analytic spaces for G=(C,+), C^× and finite sign groups)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Principal bundle (PGL_n-torsors over C×(DM quotient stack), étale/fppf locally trivial)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Principal algebraic bundle (fppf torsors under a group scheme on P^1, constant off 0,∞ with Iwahori-type level subgroups there)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Principal bundle (étale and v-topological G-torsors on adic spaces, G an analytified reductive group)

### Verdier dual

In a sheaf-theoretic six-operation setting with f:X→S and coefficients Λ, the relative Verdier dual of A is D_{X/S}(A)=RHom_X(A,f^!Λ_S). The evaluation pairing induces A→D_{X/S}D_{X/S}A; this is a biduality equivalence only on the appropriate dualizable or constructible subcategory.

Built on: Derived Hom; Exceptional inverse image.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [DiamondSixOperations §S6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondSixOperations) (narrower); [VStackSheavesAndLisseCategories §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategories) (same); [EtaleCohomologyFoundations §F.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (narrower).  
Needed by 6 papers (not checked):

- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Verdier dual (relative dual on small v-stacks over Spa(C,O_C))
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Verdier dual (relative étale duality for schemes)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Verdier duality (absolute dual D_X=RHom(−,a^!Q) on constructible complexes on complex varieties and stacks)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Verdier duality (absolute duality D_X=RHom(−,a^!Q) on complex varieties and stacks)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Verdier duality (duality on constructible regular-holonomic D-module complexes, derived Hom into the dualising D-module, glued along smooth charts of stacks)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Verdier duality (absolute dual D_X K=RHom(K,a_X^!Q) on constructible Q-complexes of complex varieties/stacks)

### Witt vector affine Grassmannian

Also: Mixed-characteristic affine Grassmannian.  
For a reductive group scheme G over Z_p, define on perfect F_p-algebras R the Witt loop groups L⁺G(R)=G(W(R)) and LG(R)=G(W(R)[1/p]); the Witt vector affine Grassmannian is the fpqc quotient LG/L⁺G. For G=GL_n it parametrizes finite projective W(R)-lattices in W(R)[1/p]^n, with the usual fpqc descent interpretation.

Built on: Witt vector lattice; Perfection of a scheme; Torsor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [GeometricSatakeAndFusion §0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GeometricSatakeAndFusion); [SheafTheoreticSmithTheory §3.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafTheoreticSmithTheory) (narrower); [FormalConnectionsOpers §3A.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FormalConnectionsOpers) (narrower).  
Status of the work: defined in GeometricSatakeAndFusion §0.16.  
Needed by 6 papers (checked):

- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Witt vector affine Grassmannian (GL_n, with bounded-lattice subfunctors and their filtered union)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Witt vector affine flag variety (parahoric Witt affine flag quotient on perfect residue algebras)
- [Xuhua He, *Cordial elements and dimensions of affine Deligne–Lusztig varieties*, Forum of Mathematics, Pi (2021)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/A0F34FDF4105CBC68BD961812700E85E): as Affine flag variety (Iwahori affine flag ind-space in equal or mixed characteristic)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Affine Grassmannian (ramified coefficient ring O and reductive integral model)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Affine Grassmannian (equal-characteristic affine Grassmannian Gr_{G,x}=L_xG/L_x^+G at a point x of a curve (G-bundles on the formal disc trivialised off x), an ind-scheme)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Affine Grassmannian (equal-characteristic complex affine Grassmannian G((z))/G[[z]] with orbits of dominant coweights)

### Bounded power torsion

Also: Bounded p-power torsion; Bounded p^∞-torsion; Bounded torsion; Bounded primary torsion.  
For an element a of a ring A and an A-module M, the a-power torsion is M[a^∞]=⋃_{n≥1}ker(a^n:M→M). It is bounded if a^N M[a^∞]=0 for some integer N, equivalently this union stabilizes.

Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings). Places: [DerivedModuleAlgebra §1.10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedModuleAlgebra) (same); [DerivedDeRhamCohomology §Completed PD envelopes and the derived-completion comparison.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DerivedDeRhamCohomology) (narrower).  
Status of the work: defined in DerivedModuleAlgebra §1.10.  
Needed by 5 papers (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Bounded element-power torsion (a=ϖ, not necessarily p); Bounded p-power torsion (a=p)
- [Baptiste Morin, *Topological Hochschild homology and zeta values*, Duke Mathematical Journal 173 (2024), no. 13](https://doi.org/10.1215/00127094-2023-0067): as Ring with bounded torsion (commutative rings, at p and at all primes)
- [Bhargav Bhatt, Peter Scholze, *Prisms and prismatic cohomology*, Annals of Mathematics 196 (2022), no. 3](https://doi.org/10.4007/annals.2022.196.3.5): as Bounded p-power torsion (p-primary torsion in rings and modules)
- [Johannes Anschütz, Arthur-César Le Bras, *Prismatic Dieudonné Theory*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Bounded p-power torsion (p-primary torsion)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Bounded p-power torsion (p-primary torsion)

### Calabi–Yau variety

In the strict cohomological convention, a Calabi–Yau variety of dimension n is a smooth proper geometrically connected variety with ω_X≅O_X and H^i(X,O_X)=0 for 0<i<n. Projectivity and geometric or topological simple connectedness are extra conditions unless explicitly included in the convention.

Built on: Dualizing sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [LogCalabiYauPairs §2.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [LogCalabiYauPairs §2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower).  
Status of the work: planned for LogCalabiYauPairs, after §2.4.  
Needed by 5 papers (not checked):

- [Olivier Benoist, Olivier Wittenberg, *On the integral Hodge conjecture for real varieties, I*, Inventiones Mathematicae (2020)](https://www.math.univ-paris13.fr/~wittenberg/): as Calabi–Yau variety (threefolds with trivial canonical bundle and H¹(O)=H²(O)=0)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Calabi–Yau variety (projective varieties allowing terminal singularities; cohomological vanishing convention)
- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Calabi–Yau variety (smooth projective over an algebraically closed field of characteristic p; strict convention H^i(O)=0 for 0<i<n)
- [S. Feyzbakhsh, R. P. Thomas, *Rank r DT theory from rank 0*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0050): as Calabi–Yau variety (weak convention: smooth complex projective threefold with K_X≅O_X; no vanishing of H^1(O_X), no simple connectedness)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Calabi–Yau manifold (compact Kähler manifolds with vanishing first Chern class (weak convention))

### Complex analytic subset

A closed complex analytic subset of a complex analytic space is a closed subset locally defined by holomorphic equations, with its reduced analytic structure when no other structure is specified. Its irreducible components are the maximal closed analytic subsets not expressible as a union of two proper closed analytic subsets.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [ComplexComparisonPartII §C0.2 Coherent analytic ideals and nilpotent quotients](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower); [ComplexKahlerGeometry §3.4 Local algebra, the Nullstellensatz, coherence and singular loci](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower).  
Status of the work: defined in ComplexComparisonPartII §C0.6.  
Needed by 5 papers (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Complex analytic subset and irreducible analytic component (general)
- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Complex analytic subvariety (reduced closed analytic subsets and their irreducible components)
- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Complex analytic subset (closed reduced pure-dimensional analytic subset of a complex manifold, with its singular set)
- [Olivier Benoist, *Étale cohomology of algebraic varieties over Stein compacta*, Inventiones mathematicae 240 (2025), no. 2](https://doi.org/10.1007/s00222-025-01323-2): as Closed analytic subset (closed analytic subsets of complex spaces, as point sets)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Complex analytic subset (closed analytic subsets of complex orbifolds, tested in orbifold charts)

### Contracted product

For a right A-torsor P on a site and a left A-object Y, the contracted product P×^A Y is the sheaf quotient of P×Y by (p,y)·a=(pa,a^{-1}y). It is locally isomorphic to Y with descent prescribed by the torsor. Algebraic or linear structures on Y descend when the A-action preserves them.

Built on: Torsor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §1.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [AutomorphicBundles §0.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AutomorphicBundles) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.16.  
Needed by 5 papers (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Contracted product (twisting group schemes, bundles and Lie algebras by torsors)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Contracted product (fpqc quotient LG×^{L^+G}Gr_G)
- [Tommaso Maria Botta, Richárd Rimányi, *Bow varieties: Stable envelopes and their 3d mirror symmetry*, Duke Mathematical Journal 174 (2025), no. 13](https://doi.org/10.1215/00127094-2025-0002): as Tautological bundle of a bow variety (T-equivariant tautological bundle xi_X = (stable locus) x^G W_X of a bow variety, from the free G-quotient of the stable locus and the G-representation W_X)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Associated bundle (associated vector bundles μ_T^{-1}(0)×_{T^Q}A over the torus quotient X//T^H, and the line bundles L_α of weights α)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Contracted product (torsors under group sheaves and torsors under Picard stacks acting on stacks)

### Contraction morphism

Also: Contraction.  
A contraction is a proper morphism f:X→Y for which the natural map O_Y→f_*O_X is an isomorphism. In the minimal model program one usually additionally requires projectivity, and that is the convention in this instance.

Built on: Projective morphism.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (wider).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.4.  
Needed by 5 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Contraction (projective morphisms with f_*O_X=O_Z)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Extremal contraction (projective contraction of a negative extremal ray, relative Picard number one)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Contraction of an extremal face (contraction of a (K_X+Δ)-negative extremal face, contracting exactly the curves with class in the face)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Flipping contraction (flipping contraction for a foliated pair: small birational contraction of a (K_F+Δ)-negative extremal ray, relative Picard number one)
- [C. Casagrande, *Fano 4-folds with \(b_{2}>12\) are products of surfaces*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01236-6): as Contraction (surjective morphism with connected fibres between normal projective complex varieties (equivalent to f_*O_X=O_Y in characteristic zero)); Elementary contraction (elementary contraction: ρ(X)−ρ(Y)=1, for Fano 4-folds); Divisorial contraction (divisorial elementary contraction (birational, exceptional locus a prime divisor), incl. type (3,2) in dimension four); Small contraction (small elementary contraction (birational, exceptional locus of codimension at least two))

### D-module

For a smooth variety X over a characteristic-zero field, D_X is the sheaf of differential operators generated by O_X and vector fields, with [v,f]=v(f) and the vector-field Lie relations. A left D-module is a sheaf of left modules over D_X; an integrable connection on a finite-rank vector bundle is equivalently such a module locally free of finite rank over O_X. Left and right D-modules are interchanged by tensoring with the canonical bundle.

Built on: Flat connection; Dualizing sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SpringerResolutionAndCharacteristicCycles §8.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles) (same); [SpringerResolutionAndCharacteristicCycles §9.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SpringerResolutionAndCharacteristicCycles).  
Needed by 5 papers (not checked):

- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as D-module (left algebraic D-modules on smooth characteristic-zero varieties)
- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Differential operator (the sheaf D_X of analytic differential operators on C^n, its stalk D_{X,0}, and D_{X,0}[S] with central parameters); D-module (left modules over analytic D_X, or over D_{X,0}[S] in the local parametric setting); Cyclic D-module (cyclic D-submodules D_X·f^{λ−1} and D_{X,0}[S]F^S generated by one section)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as D-module (algebraic left D-modules on smooth complex varieties)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as D-module (right D-modules, derived and unbounded, as the DG category D(Y), extended to prestacks locally almost of finite type by !-pullback)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as D-module (left D_X-modules quasi-coherent over O_X on smooth complex varieties)

### De Rham isomorphism

Also: De Rham theorem; De Rham comparison; De Rham integration map; De Rham comparison map; De Rham pairing; Period of a closed form; De Rham homomorphism; Integration map.  
For a smooth manifold M, integration of closed differential k-forms over smooth singular k-simplices induces a natural isomorphism H^k_dR(M;R)≅H^k(M;R) (hence with C coefficients), compatible with wedge and cup products. For complex manifolds and smooth complex varieties, the hypercohomology of the holomorphic (resp. algebraic) de Rham complex is likewise isomorphic to H^k(X;C).

Built on: Singular cohomology; de Rham complex; Exterior derivative.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [DifferentialGeometry §Layer 8: the de Rham theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DifferentialGeometry) (narrower); [ComplexKahlerGeometry §5.5 Complex-coefficient integration and de Rham cohomology (K5a)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexKahlerGeometry) (narrower); [ComplexComparisonPartII §C5.1 The ordinary comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexComparisonPartII) (narrower).  
Status of the work: defined in DifferentialGeometry (Layer 8).  
Needed by 5 papers (not checked):

- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as De Rham comparison (smooth manifolds, complex coefficients, integration over smooth singular simplices)
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as De Rham comparison (class in H^2(X^an;C) of a closed holomorphic 2-form via the analytic de Rham complex)
- [Ronan J. Conlon, Hans-Joachim Hein, *Classification of asymptotically conical Calabi–Yau manifolds*, Duke Mathematical Journal 173 (2024), no. 5](https://doi.org/10.1215/00127094-2023-0030): as De Rham comparison map (comparison isomorphism for Kähler classes)
- [Hongyi Liu, *A compactness theorem for hyperkähler 4-manifolds with boundary*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0037): as Integral of a closed form over a homology class (periods of closed 2-forms on integral classes of a 4-manifold with boundary)
- [Jakob Hedicke, Egor Shelukhin, *Nonorderability and the contact Hofer norm*, Duke Mathematical Journal 175 (2026), no. 17](https://doi.org/10.1215/00127094-2026-0001): as De Rham comparison (degree two, to define integrality of symplectic classes)

### Hitchin fibration

The Hitchin fibration sends a D-twisted G-Higgs bundle (P,θ) on a smooth proper curve to the section χ(θ) of c_D obtained from its invariant polynomials. It is a morphism from the Higgs moduli stack to the Hitchin base and descends to rigidifications or moduli spaces when those exist. A fiber is the corresponding scheme-theoretic or stack-theoretic fiber product, retaining automorphisms in the stack version.

Built on: Moduli stack of Higgs bundles; Hitchin base; Chevalley morphism; Fiber product of stacks.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §3.6.  
Needed by 5 papers (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Hitchin fibration (Hitchin map on the Higgs stack and on its central rigidification)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Hitchin map (GL_r Higgs sheaves: coefficients of the characteristic polynomial in ⊕H^0(ω_C^m); map of coarse spaces)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Hitchin map (GL_r, K-twisted: M_Dol→⊕_{i=1}^r H^0(Σ,K_Σ^i) by the coefficients of the characteristic polynomial)
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Hitchin map (L-twisted GL_n, SL_n (trace-free) and PGL_n Hitchin maps via characteristic-polynomial coefficients, on coarse space and DM quotient); Characteristic polynomial of a Higgs field (the GL_n invariant-polynomial map θ↦coefficients of det(t−θ) in H^0(C,(K_C⊗L)^i), glued from local frames); Parabolic Hitchin map (parabolic variant (x,E,θ,F•)↦(x,χ(θ)) on stable parabolic PGL_n moduli with a moving point, to C×Â_L)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Hitchin morphism (analytic Hitchin map Hig_G→A over a p-adic curve; also the Betti version on v-bundles via the canonical Higgs field)

### Infinity-categorical sheaf

Also: ∞-categorical sheaf; Sheaf with values in an infinity category.  
For a Grothendieck site and an infinity category C with the required limits, a C-valued sheaf is a presheaf satisfying descent: its value on each object is the limit of its values on the Čech nerve of every covering family. On scheme sites expressed by single covering morphisms, also require finite disjoint unions to be carried to finite products; hyperdescent is a separate stronger requirement.

Built on: Limit in an infinity category.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings).  
Needed by 5 papers (not checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as ∞-categorical sheaf (Čech descent for infinity-category-valued presheaves on qcqs schemes)
- [Penghui Li, David Nadler, Zhiwei Yun, *Functions on the commuting stack via Langlands duality*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.5): as Derived category of sheaves on a complex algebraic stack (D(k)-valued sheaves on the analytic topology of complex algebraic (ind-)stacks, by smooth descent)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Sheaf of ∞-categories (Cat_∞-valued (C-linear or Rep(Z)-enriched) sheaves on open subsets of a complex manifold, Čech descent)
- [Shubhodip Mondal, Emanuel Reinecke, *Unipotent homotopy theory of schemes*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1064): as Higher stack (sheaves of spaces on affine A-schemes for the fpqc topology (Toën higher stacks), with sheafification and the hypercomplete subcategory)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Descent (Čech descent and étale hyperdescent for complexes, and Zariski/analytic descent of module ∞-categories)

### Local cohomology of a quasi-coherent sheaf

For a scheme X, a closed subset Z and a quasi-coherent sheaf or complex M, define RΓ_Z(X,M)=fib(RΓ(X,M)→RΓ(X\Z,M)). Its cohomology groups are the local cohomology with support in Z, and for X=Spec A one uses the sheaf associated to an A-module or complex.

Built on: Derived category; Derived global sections; Quasi-coherent sheaf.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider); [EtaleCohomologyFoundations §0.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleCohomologyFoundations) (wider); [PurityForFlatCohomology §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PurityForFlatCohomology) (wider).  
Needed by 5 papers (not checked):

- [Kęstutis Česnavičius, Peter Scholze, *Purity for flat cohomology*, Annals of Mathematics 199 (2024), no. 1](https://doi.org/10.4007/annals.2024.199.1.2): as Quasi-coherent cohomology with support (supports in Spec A_inf(A) via A_inf(A)→A/p)
- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Derived local sections (RΓ_m applied to RΓ(X,F), including direct-limit sheaves on X⁺)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Cohomology with supports (étale complexes with closed support)
- [Sam Gunningham, Pavel Safronov, *DEFORMATION QUANTIZATION AND PERVERSE SHEAVES*, Duke Mathematical Journal 175 (2026), no. 6](https://doi.org/10.1215/00127094-2025-0041): as Local cohomology (sheaf-valued RΓ_Z F for complexes of sheaves on complex manifolds, and exceptional restriction i^! (costalks))
- [Daniel Bath, *Hyperplane Arrangements Satisfy (Un)Twisted Logarithmic Comparison Theorems, Applications to $\mathscr {D}_{X}$-modules*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.17): as Local cohomology (graded local cohomology H^t_m(M) of graded modules over a polynomial ring at the homogeneous maximal ideal)

### Log resolution

Also: Embedded resolution; Log resolution of a pair.  
For a reduced variety or complex analytic space Y and a closed subset or divisor Z (e.g. the zero fibre f^{-1}(0) of a function), a log resolution is a proper birational (bimeromorphic) morphism h:X→Y from a smooth X, an isomorphism over a specified open set (e.g. the complement of the singular locus of Z), such that the exceptional locus is a divisor and Exc(h)∪h^{-1}(Z) has simple normal crossing support. Strict transforms of components of Z and exceptional components are then distinguished.

Built on: Simple normal crossing divisor; Birational map; Strict transform.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a Discrepancies of pairs, klt and lc pairs, and the non-klt locus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (same); [AlgebraicModuliForArithmeticGeometryPartII §6.1 Discrepancies of pairs, klt and lc pairs, and the non-klt locus](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same).  
Status of the work: planned for ResolutionOfSingularitiesCharacteristicZero, after §5.2.  
Needed by 5 papers (not checked):

- [Javier Fernández de Bobadilla, Tomasz Pełka, *Symplectic monodromy at radius zero and equimultiplicity of $\mu $-constant families*, Annals of Mathematics 200 (2024), no. 1](https://doi.org/10.4007/annals.2024.200.1.4): as Log resolution (analytic, of a hypersurface germ, isomorphism off the zero fibre)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Log resolution (projective log resolution of a triple (X,D,Σ) with snc inverse images; m-separating variant isomorphic off D)
- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Log resolution (log resolution of a pair: exceptional locus plus strict transform of the boundary snc)
- [Eric Jovinelly, Brian Lehmann, Eric Riedl, *Optimal bounds in Bend-and-Break*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2026.10033): as Log resolution (projective log resolution of a pair with divisorial exceptional locus (Hironaka))
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Log resolution (log resolution of a pair (X,Δ): exceptional locus divisorial, snc with the strict transform of Δ)

### Moduli stack of Higgs bundles

For a smooth proper curve X, a reductive group scheme G on X and a line bundle D, the Higgs moduli stack assigns to T the groupoid of G-torsors P on X×T with θ∈H^0(X×T,ad(P)⊗D), and isomorphisms preserving θ. Numerical or topological invariants and geometric stability may be fixed, producing the corresponding substacks. The PGL_n version retains projective-bundle stabilizers; under the usual invertibility hypotheses its fixed topological component is the quotient of fixed-determinant trace-free coarse Higgs moduli by the Jacobian n-torsion action.

Built on: Higgs bundle; Algebraic stack; Quotient stack; Jacobian variety.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [EndoscopicTransferAndUnitaryTraceComparison §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EndoscopicTransferAndUnitaryTraceComparison) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [TopologicalMirrorSymmetryForHitchinSystems §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/TopologicalMirrorSymmetryForHitchinSystems) (narrower); [CountingBundlesAndHallAlgebrasOfCurves §7.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CountingBundlesAndHallAlgebrasOfCurves) (narrower).  
Status of the work: planned for EndoscopicTransferAndUnitaryTraceComparison, after §3.6.  
Needed by 5 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Moduli stack of Higgs bundles (vector bundles of fixed rank and degree, with optional stable locus); Projective Higgs moduli stack (stable PGL_n Higgs bundles of degree class e modulo n)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Moduli stack of Higgs bundles (D-twisted principal G-Higgs bundles on a curve)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Moduli stack of Higgs sheaves (semistable ω_C-twisted GL_r Higgs sheaves of fixed rank and degree (torsion allowed), with good moduli space)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Higgs moduli space (moduli space M_Dol of stable K-twisted GL_r-Higgs bundles of rank r and degree n on a smooth projective curve, gcd(r,n)=1 (fine moduli space))
- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Dolbeault moduli space (coarse moduli space of stable rank-n degree-d L-twisted (D=K_C⊗L) Higgs bundles on a curve, gcd(n,d)=1); Fixed-determinant Higgs moduli space (fixed determinant N, trace-free, L-twisted stable Higgs bundles, μ_n-rigidified (SL_n-type coarse space)); PGL_n Higgs moduli stack (PGL_n degree-d version as the DM quotient stack [M̃/Pic^0(C)[n]])

### Moduli stack of smooth pointed curves

Also: Moduli stack of pointed curves; M_{g,n}.  
For integers g,n≥0, M_{g,n} is the stack of smooth proper geometrically connected genus-g curves with n ordered disjoint sections, with isomorphisms preserving the sections. For 2g−2+n>0 it is the smooth-curve open substack of M̄_{g,n}.

Built on: Algebraic stack; Moduli stack of stable curves.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (two readings). Places: [SchemeAndStackFoundations §4.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [MotivicStructuresInModuliOfCurves §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MotivicStructuresInModuliOfCurves) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §4.15.  
Needed by 5 papers (not checked):

- [Jonas Bergström, Carel Faber, Sam Payne, *Polynomial point counts and odd cohomology vanishing on moduli spaces of stable curves*, Annals of Mathematics 199 (2024), no. 3](https://annals.math.princeton.edu/2024/199-3/p07): as Moduli stack of smooth pointed curves (open locus in the stable-curve stack)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Moduli stack of smooth pointed curves (smooth pointed curves, especially g=7 and n≤3)
- [Aaron Landesman, Daniel Litt, *Canonical representations of surface groups*, Annals of Mathematics 199 (2024), no. 2](https://doi.org/10.4007/annals.2024.199.2.6): as Moduli stack of pointed curves (smooth pointed curves over Q and C)
- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Moduli space of curves (complex DM stack (orbifold) M_{g,n} with 2g+n>=3, S_n permuting the markings; its rational (compactly supported) cohomology)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Moduli stack of pointed curves (complex-analytic stack M_{g,n} over complex bases for hyperbolic (g,n); M_{g,1}→M_g as universal curve)

### Moduli stack of stable maps

For a projective target X and a fixed curve class β, M̄_{g,n}(X,β) is the stack of families of n-pointed stable maps of genus g and class β, with cartesian isomorphisms of pointed sources commuting with the target map. Fixing only the degree relative to a chosen ample line bundle gives the union over curve classes of that degree.

Built on: Degree of a line bundle; Deligne–Mumford stack; Stable map.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for AlgebraicGromovWittenTheory, after §3.1.  
Needed by 5 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Moduli stack of stable maps (degree-d stable maps to a smooth quintic over C)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Stable-map moduli space (Mbar_{g,n}(X,d) for compact Kähler X, as a stack or orbifold retaining stabilizers)
- [Thomas Lam, Nicolas Templier, *The mirror conjecture for minuscule flag varieties*, Duke Mathematical Journal 173 (2024), no. 1](https://doi.org/10.1215/00127094-2024-0007): as Stable map moduli stack (genus zero, r markings, homogeneous target G∨/P∨, with evaluation maps)
- [Huai-Liang Chang, Shuai Guo, Jun Li, *BCOV Feynman rule of the quintic threefold*, Duke Mathematical Journal 175 (2026), no. 4](https://doi.org/10.1215/00127094-2025-0038): as Moduli space of stable maps (stable maps of degree d to the quintic, with evaluation and forgetful maps)
- [Mark Gross, Bernd Siebert, *Intrinsic mirror symmetry*, Journal of the American Mathematical Society 39 (2026), no. 2](https://doi.org/10.1090/jams/1066): as Moduli stack of stable maps (n-pointed genus-g stable maps of fixed degree A to a target projective over a base S)

### Nisnevich topology

Also: Nisnevich site; completely decomposed étale topology; Completely decomposed site.  
A family of étale morphisms {U_i→U} is a Nisnevich covering if every point x∈U has a preimage u in some U_i with κ(x)→κ(u) an isomorphism. These coverings define the Nisnevich topology on Sm_S and on the small étale site of a scheme; it lies between the Zariski and étale topologies, and its points correspond to henselizations of local rings.

Built on: Étale morphism; Category of smooth schemes.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §2.12 Nisnevich coverings and the Nisnevich topology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same).  
Needed by 5 papers (not checked):

- [Jean Fasel, *Suslin’s cancellation conjecture in the smooth case*, Duke Mathematical Journal 174 (2025), no. 12](https://doi.org/10.1215/00127094-2024-0076): as Nisnevich topology (on Sm_k and on the small étale site of X)
- [Alexander Vishik, *Isotropic and numerical equivalence for Chow groups and Morava K-theories*, Inventiones mathematicae 237 (2024), no. 2](https://doi.org/10.1007/s00222-024-01267-z): as Nisnevich topology (smooth k-schemes)
- [Dustin Clausen, Akhil Mathew, *Hyperdescent and étale K-theory*, Inventiones Mathematicae (2021)](https://math.uchicago.edu/~amathew/): as Nisnevich site (general)
- [Peng Du, Alexander Vishik, *On the Balmer spectrum of the Morel–Voevodsky category*, Duke Mathematical Journal 174 (2025), no. 6](https://doi.org/10.1215/00127094-2024-0051): as Nisnevich topology (big Nisnevich topology on Sm/k (smooth separated finite-type k-schemes))
- [Oliver Röndigs, Markus Spitzweck, Paul Arne Østvær, *The second stable homotopy groups of motivic spheres*, Duke Mathematical Journal 173 (2024), no. 6](https://doi.org/10.1215/00127094-2023-0023): as Nisnevich topology (big Nisnevich topology on Sm_S (S = Spec F), equivalently generated by elementary distinguished squares)

### Normal crossing divisor

Also: Normal crossing variety; nc divisor; Reduced normal crossing scheme; Double curve; Triple point; Normal crossings divisor; Normal-crossing divisor; NC divisor.  
A reduced divisor D in a regular scheme X has normal crossings if, étale (or analytically) locally at each point, it is defined by x_1⋯x_k=0 for part of a regular system of parameters; it has simple normal crossings if in addition its components are regular. Abstractly, a normal crossing variety is a scheme étale locally isomorphic to such a divisor. Its double locus is its singular locus; on a surface, the triple points are the points with three local branches.

Built on: Simple normal crossing divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §4.17 Strict normal crossings divisors](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [LogCalabiYauPairs §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/LogCalabiYauPairs) (narrower); [AdicSpacesPartIV §Smooth pairs: a smooth adic space with a strict normal crossings divisor.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartIV) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §4.17.  
Needed by 5 papers (not checked):

- [Valery Alexeev, Hulya Arguz, Pierrick Bousseau, *The KSBA moduli space of stable log Calabi–Yau surfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10014): as Normal crossing divisor (reduced normal crossing surfaces with double curves and triple points; snc variant)
- [Frank Calegari, David Geraghty, appendix with Michael Harris, *Minimal modularity lifting for nonregular symplectic representations*, Duke Mathematical Journal (2020)](https://math.uchicago.edu/~fcale/research.html): as Normal crossings divisor (Reduced toroidal boundary, with the simple variant when components are smooth)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Normal-crossing divisor (étale-local crossings allowing self-intersections of global components)
- [Tongmu He, *Perfectoidness via Sen theory and applications to Shimura varieties*, Journal of the American Mathematical Society 39 (2026), no. 1](https://doi.org/10.1090/jams/1060): as Normal crossings divisor (reduced effective Cartier divisor on a regular scheme via regular parameter systems; strict (simple) version assumed)
- [Juan Rodríguez Camargo, *Locally analytic completed cohomology*, Journal of the American Mathematical Society 39 (2026), no. 4](https://doi.org/10.1090/jams/1077): as Normal crossings divisor (reduced divisor on a smooth variety or smooth rigid space, étale/analytic-locally a union of coordinate hyperplanes)

### Polarized variation of Hodge structure

Also: polarized Z-VHS; integral VHS.  
A polarized integral variation of pure Hodge structure of weight w consists of a finite free Z-local system L, a decreasing exhaustive separated holomorphic filtration on L⊗O, and a flat integral (−1)^w-symmetric bilinear form Q whose fibers are polarized Hodge structures. Require Griffiths transversality and the Hodge–Riemann sign convention i^{p−q}(−1)^{w(w−1)/2}Q(v,v̄)>0 on nonzero v of type (p,q); rational and real variants replace the coefficient lattice.

Built on: Griffiths transversality.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraData §3.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same); [ShimuraData §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same); [ShimuraData §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (wider).  
Needed by 5 papers (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Polarized integral variation of Hodge structure (polarized integral variations and rational scalar extensions)
- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Polarized variation of Hodge structure (integral lattice and flat integral polarization)
- [Javier Fresán, Claude Sabbah, Jeng-Daw Yu, *Hodge theory of Kloosterman connections*, Duke Mathematical Journal (2022)](https://arxiv.org/abs/1810.06454): as Variation of Hodge structure (rational pure variations and their polarizable subcategory)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Polarizable variation of Hodge structures (integral, polarizable (a flat rational polarization exists); weights summed componentwise)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Variation of Hodge structure (rational polarizable VHS on smooth complex varieties, admissible at the boundary)

### Pullback of a Cartier divisor

If D is a Cartier divisor on Y with local meromorphic equations g_i and f:X→Y is a morphism for which their pullbacks are defined and remain non-zero-divisors, the pulled-back equations define f^*D. This applies in particular to dominant morphisms of integral schemes, and for a Q-Cartier divisor set f^*D=(1/m)f^*(mD) for any positive Cartier multiple, independent of the choice of m.

Built on: Rational Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [MultiplierIdealsOfPairsAndPointSeparation §9.10a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RiemannHypothesisForDirichletLFunctions/MultiplierIdealsOfPairsAndPointSeparation) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §0.7.  
Needed by 5 papers (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Pullback of a Cartier divisor (dominant maps of integral schemes; Q-Cartier extension)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Pullback divisor (dominant morphisms, Q-Cartier by division; total transform μ*D with coefficients N_i)
- [Ziquan Zhuang, *Direct summands of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01281-1): as Pullback of a Q-Cartier divisor (Q-Cartier divisors along dominant morphisms, via a Cartier multiple)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Pullback of a Q-Cartier divisor (Q-Cartier divisors along proper birational (dominant) morphisms of normal varieties)
- [Lukas Braun, Daniel Greb, Kevin Langlois, Joaquín Moraga, *Reductive quotients of klt singularities*, Inventiones mathematicae 237 (2024), no. 3](https://doi.org/10.1007/s00222-024-01280-2): as Pullback of a Q-Cartier divisor (Q-Cartier divisors along birational morphisms of normal varieties)

### Q-Gorenstein scheme

In the normal convention, a Q-Gorenstein scheme is a normal scheme with a canonical Weil divisor K_X for which some positive multiple is Cartier. The property is independent of the chosen canonical divisor; nonnormal versions require a separately specified reflexive canonical-sheaf convention.

Built on: Canonical divisor; Rational Cartier divisor.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §0.7.  
Needed by 5 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Q-Gorenstein scheme (normal Q-Gorenstein schemes, including complete local rings)
- [Hanlin Cai, Seungsu Lee, Linquan Ma, Karl Schwede, Kevin Tucker, *Perfectoid signature, perfectoid Hilbert-Kunz multiplicity, and an application to local fundamental groups*, Inventiones mathematicae 244 (2026), no. 2](https://doi.org/10.1007/s00222-025-01399-w): as Q-Gorenstein ring (normal local domains with Q-Cartier K_R)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as m-Gorenstein variety (m-Gorenstein with fixed index m: omega_{Y,m} = i_*(Omega^d_{Y_sm})^{tensor m} invertible, for normal equidimensional finite-type k-schemes, with the natural map from (Omega^d_Y)^{tensor m})
- [Chi Li, Zhengyi Zhou, *Kähler compactification of \(\mathbb{C}^{n}\) and Reeb dynamics*, Inventiones mathematicae 243 (2026), no. 1](https://doi.org/10.1007/s00222-025-01377-2): as Gorenstein singularity (normal Q-Gorenstein varieties (kK_C Cartier for some k>0), and the index-one (K_C Cartier) case called Gorenstein in the paper)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Q-Gorenstein variety (normal Q-Gorenstein varieties, no Cohen–Macaulay assumption)

### Quasi-coherent sheaf

Also: quasi-coherent sheaf on an algebraic stack; cartesian sheaf on the lisse-étale site; line bundle on a stack; D_qc(X); Quasicoherent sheaf.  
On a ringed space a sheaf of modules is quasi-coherent if locally it is a cokernel of a map of free modules; on a scheme this means it is M̃ on affine opens. On an algebraic stack X it is a cartesian sheaf of O_X-modules on the lisse-étale (or big fppf) site, equivalently quasi-coherent sheaves F_U on schemes U smooth over X with isomorphisms f^*F_V≅F_U for smooth f:U→V over X satisfying the cocycle condition. It supports pullback, pushforward along quasi-compact quasi-separated morphisms and the derived category D_qc(X).

Built on: Algebraic stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.22 Quasi-coherent modules on stacks](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §1.11 Quasi-coherent modules on an algebraic space](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [PrismaticCohomologyPartII §4.0 Quasi-coherent complexes, descent and formal completion](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomologyPartII) (wider); [SchemeAndStackFoundations §2.18 Derived categories of quasi-coherent complexes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [FunctorOfPoints §Layer 2: modules, quasi-coherent sheaves and descent](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/FunctorOfPoints) (narrower).  
Needed by 5 papers (not checked):

- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Quasi-coherent sheaf on an algebraic stack (Artin stacks, including invertible and ideal sheaves, f^*, f_*, D_qc and Lf^*)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Quasi-coherent sheaf on a stack (quasi-coherent sheaves on algebraic stacks via smooth charts)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Derived quasicoherent sheaf (QCoh(Y) as a presentable DG category on a derived prestack, the limit of module categories over derived affines mapping to Y)
- [Bhargav Bhatt, Akhil Mathew, *Syntomic complexes and p-adic étale Tate twists*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Quasicoherent sheaf (quasicoherent modules on Hodge–Tate stacks)
- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Quasi-coherent sheaf (quasi-coherent modules and ideals on algebraic stacks)

### Section ring

For a line bundle L on X, its section ring is the graded ring R(X,L)=⊕_{n≥0}H⁰(X,L^{⊗n}) with multiplication of sections. For a Weil divisor D on a normal scheme use the divisorial sheaves O_X(nD); the relative construction uses f_*O_X(nD), and for rational divisors a rounding convention such as floor(nD) must be specified.

Built on: Invertible sheaf; Reflexive sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (narrower).  
Status of the work: planned for AlgebraicModuliForArithmeticGeometryPartII, after §3.3.  
Needed by 5 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Section ring (line-bundle section rings and reflexive Weil-divisor section algebras)
- [Christopher Hacon, Jakub Witaszek, *On the relative minimal model program for fourfolds in positive and mixed characteristic*, Forum of Mathematics, Pi (2023)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/90D8AB5A81D5A4AA0B008C3B0CFC8878): as Section ring (normal varieties, integral Weil divisors and divisible Cartier multiples)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Invariant section ring (H-invariant subring ⊕_k H⁰(X,L^k)^H of the section ring of a (character-twisted) linearised ample line bundle; Veronese powers clear denominators)
- [Purnaprajna Bangere, Justin Lacini, *Syzygies of adjoint linear series on projective varieties*, Duke Mathematical Journal 174 (2025), no. 3](https://doi.org/10.1215/00127094-2024-0035): as Section ring of a line bundle (section ring R(X,L) of a line bundle, as a graded module over Sym^•H⁰(X,L))
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Section ring (R(X,−r(K_X+Δ)) with its valuation filtrations)

### Semiample divisor

A Q-Cartier divisor D on X is semiample over S if some positive Cartier multiple mD has O_X(mD) generated relative to S. Relative generation means that the evaluation f^*f_*O_X(mD)→O_X(mD) is surjective.

Built on: Rational Cartier divisor.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometryPartII §3.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometryPartII) (same).  
Needed by 5 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Semiample divisor (relative Q-Cartier divisors and line bundles)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Semiample line bundle (relative line bundles)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Semi-ample divisor (Cartier divisors and line bundles on proper varieties; |mD| gives a morphism to a projective variety)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Semiample line bundle (line bundles, absolute and relative to a base)
- [Jakub Witaszek, *Relative semiampleness in mixed characteristic*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0053): as Semiample line bundle (relatively semiample line bundles over S, over S_Q and over residue fields)

### Smooth morphism of rigid-analytic spaces

A morphism of rigid-analytic spaces is smooth if locally on source and target it factors as an étale morphism to a relative rigid polydisc followed by projection. It has relative dimension d when the polydisc can be chosen of dimension d.

Built on: Relative rigid polydisc; Étale morphism of rigid-analytic spaces.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicEtaleGeometry §A2.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicEtaleGeometry) (wider); [AdicSpacesPartII §R0.16](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (wider).  
Needed by 5 papers (not checked):

- [Bogdan Zavyalov, *Mod-p Poincaré Duality in p-adic analytic geometry*, Annals of Mathematics 201 (2025), no. 3](https://doi.org/10.4007/annals.2025.201.3.2): as Smooth morphism of rigid-analytic spaces (smooth pure-dimensional structural morphisms)
- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as Smooth affinoid algebra (structural morphism of an affinoid rigid space to Spa(K))
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Smooth morphism of analytic adic spaces (analytic adic spaces with étale relative-polydisc charts)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Smooth analytic morphism (smooth maps of rigid spaces (étale to a relative polydisc), plus a levelwise version on dagger varieties)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Smooth morphism of adic spaces (smooth rigid spaces over K, étale over a relative affinoid torus)

### Stabilization morphism

For a family of prestable n-pointed genus-g curves with 2g−2+n>0, stabilization contracts the rational components that violate the stable-curve condition and produces a stable pointed curve. Forgetting a map, auxiliary fields, or some markings followed by this contraction gives the corresponding stabilization morphism to M̄_{g,n}.

Built on: Moduli stack of stable curves; Stable pointed curve.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReduction §9.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §9.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [StableReduction §8.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [StableReduction §11.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (narrower); [ComplexCurveModuli §7.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ComplexCurveModuli) (narrower).  
Needed by 5 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Stabilization map (forgetting stable maps or NMSP fields and then stabilizing)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Forgetful morphism (forget one marking and stabilize, with stable target)
- [Sam Payne, Thomas Willwacher, *Weight 2 compactly supported cohomology of moduli spaces of curves*, Duke Mathematical Journal 173 (2024), no. 16](https://doi.org/10.1215/00127094-2024-0003): as Forgetful morphism of moduli spaces of curves (pi: M_{g,1} -> M_g for g>=2 on smooth curves (no contraction needed), the universal curve; pullback on compactly supported cohomology)
- [D. Holmes, S. Molcho, R. Pandharipande, A. Pixton, J. Schmitt, *Logarithmic double ramification cycles*, Inventiones mathematicae 240 (2025), no. 1](https://doi.org/10.1007/s00222-025-01318-z): as Stabilization (contraction of the exceptional components of a quasi-stable curve, and of the exceptional vertices of a quasi-stable graph)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Forgetful morphism (forgetful maps p_m:M̄_{g,n+m}→M̄_{g,n} forgetting the last m markings and stabilizing)

### Tensor product of dg categories

Also: External product of dg categories; Box product; Derived tensor product of dg categories.  
For dg categories A,B over k, A⊗B has objects pairs (a,b) and Hom complexes Hom_A(a,a′)⊗_k Hom_B(b,b′) with the tensor differential and Koszul-signed composition; taking derived (flat) replacements and the pretriangulated idempotent-complete hull gives the tensor product of enhanced triangulated categories, whose ind-completion is the Lurie tensor product. For categories of sheaves on stacks it is realized by external products E⊠F on the product, and relative versions are taken over a monoidal base (e.g. Perf(BT) or k((β))).

Built on: Tensor product of presentable categories.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for LocalizationOfDGCategories, after §1.4.  
Needed by 5 papers (not checked):

- [Tudor Pădurariu, Yukinobu Toda, *Categorical and K-theoretic Donaldson–Thomas theory of C3 (part I)*, Duke Mathematical Journal 173 (2024), no. 10](https://doi.org/10.1215/00127094-2023-0048): as External product of differential graded categories (external products of dg categories of sheaves and matrix factorizations, relative over C((β)) or BT)
- [Johannes Krah, *A phantom on a rational surface*, Inventiones mathematicae 235 (2024), no. 3](https://doi.org/10.1007/s00222-023-01234-0): as Exterior product of subcategories (box product A⊠B⊂D^b(X×Y) of admissible subcategories: thick triangulated closure of Lp_X^*A⊗^L Lp_Y^*B)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Tensor product of dg categories (pretriangulated idempotent-complete tensor product realized by external products of coherent complexes)
- [Alexander Kuznetsov, Evgeny Shinder, *Derived categories of Fano threefolds and degenerations*, Inventiones mathematicae 239 (2025), no. 2](https://doi.org/10.1007/s00222-024-01304-x): as Base change of a linear category (base change C_T=C⊗_{Perf(S)}Perf(T) of an S-linear category (idempotent-complete, enhanced), realized in D^b(X×_S T); categorical fibres at points); Derived tensor product of differential graded categories (derived, pretriangulated idempotent-complete Morita-invariant tensor product, absolute and relative over Perf(S); extension of scalars C⊗_{Perf(S)}Perf(T))
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Tensor product of dg categories (pretriangulated idempotent-completed tensor product realized by external products of coherent complexes)

### Tilt of a perfectoid space

Also: Perfectoid tilting.  
For an affinoid perfectoid pair (R,R^+), set R^{+flat}=lim_{x↦x^p}R^+/p and R^flat=R^{+flat}[1/ϖ^flat], for a compatible topologically nilpotent unit; use the associated perfectoid topology. Tilts of charts glue to a characteristic-p perfectoid space X^flat. An untilt of S is a perfectoid space S^sharp with an isomorphism (S^sharp)^flat≅S; its characteristic and any map to a base are specified as additional data.

Built on: Perfectoid space; Tilt of a ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PerfectoidSpaces §P2.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (same); [DiamondsAndVStacks §D6.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower); [PerfectoidSpaces §P1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower); [PerfectoidSpaces §P1.15](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PerfectoidSpaces) (narrower).  
Status of the work: defined in PerfectoidSpaces §P2.11.  
Needed by 5 papers (checked):

- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as Untilt (untilts equipped with a chosen tilt identification, including characteristic-p untilts)
- [Peter Scholze, *Perfectoid spaces*, Publications mathématiques de l'IHÉS 116 (2012), 245–313](https://arxiv.org/abs/1111.4914): as Tilt of a perfectoid space (gluing affinoid tilts of perfectoid spaces)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as Tilt of a perfectoid space (tilting and untilts with specified base structure)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Tilt (affinoid perfectoid field tilt with its norm and valuation ring)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as Untilting (untilts of characteristic-p perfectoid spaces over K)

### Todd class

Also: td.  
For a vector bundle E with Chern roots x_i, td(E)=∏_ix_i/(1−e^{−x_i})=1+c_1/2+(c_1^2+c_2)/12+c_1c_2/24+⋯ in rational cohomology (or rational Chow groups); td(X)=td(T_X) for smooth X. It is multiplicative in exact sequences and appears in Hirzebruch–Riemann–Roch χ(X,E)=∫_Xch(E)td(X).

Built on: Chern class; Chern character.  
Tau Ceti roadmaps: each roadmap below states the notion in part of this generality; together they cover the cases these papers use (three readings). Places: [SchemeAndStackFoundations §5.4 Projective bundles and Chern classes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower); [CharacteristicClasses §6.1 Multiplicative sequences and bundle-level genera (C6.1)](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CharacteristicClasses) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §5.4.  
Needed by 5 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Todd class (tangent bundles of surfaces; td(K3)=1+2[pt])
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Todd class (rational Chow cohomology, virtual bundles)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Todd class (tangent Todd class of K3 and abelian surfaces and its square root)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Todd class (td(S) of a smooth projective surface)
- [Olivier Debarre, Daniel Huybrechts, Emanuele Macrì, Claire Voisin, *Computing Riemann–Roch polynomials and classifying hyper-Kähler fourfolds*, Journal of the American Mathematical Society 37 (2024), no. 1](https://doi.org/10.1090/jams/1016): as Todd class (td(T_X) of a compact complex manifold)

### Twisted character variety

Also: Betti moduli space; Twisted Betti moduli space; Character variety; SL(2,C) character variety; X(Γ); Variety of characters.  
For a compact Riemann surface of genus g, a complex reductive group G and a central element ζ∈Z(G), the twisted character variety is the affine GIT quotient {(a_1,b_1,…,a_g,b_g)∈G^{2g}: ∏_j a_j b_j a_j^{−1} b_j^{−1}=ζ}//G by simultaneous conjugation. For G=GL_n or SL_n and ζ=exp(2πid/n)I_n with gcd(n,d)=1 all such tuples are irreducible and the quotient is smooth; ζ=1 gives the ordinary character variety Hom(π_1,G)//G.

Built on: Affine GIT quotient.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SurfaceGroupCharacterVarieties §7.2 The affine quotient and the complex comparison](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower); [SurfaceGroupCharacterVarieties §7.1 The character variety and its topology](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SurfaceGroupCharacterVarieties) (narrower).  
Status of the work: planned for SurfaceGroupCharacterVarieties, after §7.2.  
Needed by 5 papers (not checked):

- [Davesh Maulik, Junliang Shen, *The $P=W$ conjecture for $\mathrm{GL}_n$*, Annals of Mathematics 200 (2024), no. 2](https://doi.org/10.4007/annals.2024.200.2.3): as Twisted character variety (GL_n and SL_n with ζ=exp(2πid/n)I_n, gcd(n,d)=1)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Character variety (untwisted GL_r(C) character variety Hom(π_1(C∖D),GL_r(C))//GL_r(C) of a punctured curve)
- [Davesh Maulik, Junliang Shen, Qizheng Yin, *Perverse filtrations and Fourier transforms*, Acta Mathematica 234 (2025), no. 1](https://doi.org/10.4310/acta.2025.v234.n1.a1): as Character variety (twisted GL_r Betti moduli space for degree n, with monodromy exp(2πin/r)I)
- [Anton Mellit, *Toric stratifications of character varieties*, Publications mathématiques de l'IHÉS 142 (2025), no. 1](https://doi.org/10.1007/s10240-025-00158-0): as Character variety (GL_n(C), punctured surfaces with generic prescribed conjugacy classes of local monodromy)
- [Siqi He, Richard Wentworth, Boyu Zhang, *\(\mathbb{Z}/2\) harmonic 1-forms, ℝ-trees, and the Morgan-Shalen compactification*, Inventiones mathematicae 245 (2026), no. 3](https://doi.org/10.1007/s00222-026-01425-5): as SL(2,C) character variety (G=SL(2,C), Γ=π₁ of a closed 3-manifold, classical topology)

### v-cover

Also: Universally subtrusive morphism (qcqs valuative convention).  
A morphism Y→X of qcqs schemes is a v-cover if each map Spec(V)→X for a valuation ring V lifts to Y after a faithfully flat extension of valuation rings V⊂W. The v-topology on general schemes uses families admitting, over each affine open of the target, a finite refinement by affine opens whose disjoint union has this lifting property.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [PrismaticCohomology §2.0](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/PrismaticCohomology) (narrower); [ArcTopologyAndDescent §1.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ArcTopologyAndDescent); [DiamondsAndVStacks §D2.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DiamondsAndVStacks) (narrower).  
Status of the work: defined in ArcTopologyAndDescent §1.7.  
Needed by 5 papers (checked):

- [Bhargav Bhatt, Akhil Mathew, *The arc-topology*, Duke Mathematical Journal (2021)](https://math.uchicago.edu/~amathew/): as v-cover (arbitrary-rank valuation rings and qcqs schemes)
- [Bhargav Bhatt, Peter Scholze, *Projectivity of the Witt vector affine Grassmannian*, Inventiones Mathematicae (2017)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Universally subtrusive morphism (universally subtrusive qcqs morphisms characterized by valuation lifting)
- [Ian Gleason, Dong Gyu Lim, Yujie Xu, *The connected components of affine Deligne–Lusztig varieties*, Inventiones Mathematicae (2026)](https://link.springer.com/journal/222/volumes-and-issues/243-2): as v-topology (quasi-compact covering criterion on perfectoid spaces)
- [Peter Scholze, *Étale cohomology of diamonds*, arXiv:1709.07343](https://arxiv.org/abs/1709.07343): as v-topology (perfectoid-space v-covering families)
- [Ben Heuer, Daxin Xu, *𝑝-Adic non-abelian Hodge theory for curves via moduli stacks*, Journal of the American Mathematical Society 39 (2026), no. 3](https://doi.org/10.1090/jams/1065): as v-topology (v-topology on perfectoid spaces over K (quasi-compact covering criterion), site Perf_K,v)

### Algebraic hypersurface

Also: Codimension-one algebraic subvariety.  
A hypersurface in a variety X is a closed subvariety of pure codimension one. In a smooth ambient variety this has the associated effective Cartier divisor structure locally; in singular ambient spaces pure codimension one alone need not imply local principality.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [SchemeAndStackFoundations §0.9a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §0.9a.  
Needed by 4 papers (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Algebraic hypersurface (possibly reducible codimension-one closed subset of A_g)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Projective hypersurface (degree-d hypersurface V(F)⊂P^{n+1}_C with its scheme structure; smooth in the paper)
- [Jan Lange, Stefan Schreieder, *On the rationality problem for low degree hypersurfaces*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10016): as Hypersurface of degree d in projective space (degree-d hypersurfaces V(F) in P^{N+1}_k cut out by one homogeneous form)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Projective hypersurface (smooth degree-d hypersurfaces in P^{n+1}_C cut out by one homogeneous polynomial)

### Algebraic variety

Also: Variety; k-variety; Variety over a field.  
An algebraic variety over a field k is a separated scheme of finite type over k, morphisms being k-morphisms and X(k) its k-points. Conventions differ in the extra conditions built in: many texts require integrality (often geometric integrality), others only reducedness, and some (e.g. in Witt-vector or MMP work) only connectedness, allowing non-reduced and reducible schemes; the convention must be stated.

Built on: Morphism locally of finite type.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SheafConvolutionOnAbelianVarieties §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SheafConvolutionOnAbelianVarieties) (same); [EtaleHomotopyTypes §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleHomotopyTypes) (same); [HeightsRationalPointsAndObstructionsPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/HeightsRationalPointsAndObstructionsPartII) (same); [MixedHodgeModulesAndIrregularHodgeTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/MixedHodgeModulesAndIrregularHodgeTheory) (narrower); [ColemanIntegrationPartII §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ColemanIntegrationPartII) (narrower); [RealSurfacePeriodIndex §0.5a](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/RealSurfacePeriodIndex) (narrower).  
Needed by 4 papers (not checked):

- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Variety (connected, separated, finite type over a perfect field; not necessarily reduced or irreducible; threefold = dimension 3)
- [Junyi Xie, *The existence of Zariski dense orbits for endomorphisms of projective surfaces*, Journal of the American Mathematical Society 38 (2025), no. 1](https://doi.org/10.1090/jams/1004): as Algebraic variety (reduced, separated, finite type over a field; not necessarily irreducible; X(k) the k-points)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Algebraic variety (integral separated finite-type k-schemes)
- [Paolo Cascini, Calum Spicer, *On the MMP for rank one foliations on threefolds*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.10013): as Algebraic variety (complex varieties; normal, projective, threefolds)

### Center of a valuation

Given a valuation ring V⊂K and a morphism Spec K→X, a center on X is an extension Spec V→X of that morphism, or its image point together with the induced local map. At that point x the map O_{X,x}→V is local (and domination is meant when these rings are embedded in K); a nonseparated X can have more than one center.

Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AdicCoefficientsAndComparisonsPartII §1.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (same); [AdicSpacesPartII §R0.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicSpacesPartII) (narrower).  
Needed by 4 papers (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Center of a valuation (general)
- [Nero Budur, Javier de la Bodega, Eduardo de Lorenzo Poza, Javier Fernández de Bobadilla, Tomasz Pełka, *On the embedded Nash problem*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.13): as Center of a valuation (centres of divisorial valuations on normal birational models; 'E lies over Σ' means centre contained in Σ)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Center of a divisor (center c_X(E)=f(E) of the divisorial valuation of a prime divisor over X (closure of the center point))
- [Chenyang Xu, Ziquan Zhuang, *Stable degenerations of singularities*, Journal of the American Mathematical Society 38 (2025), no. 3](https://doi.org/10.1090/jams/1055): as Center of a valuation (centers of real valuations on separated schemes; the space Val_{X,x} of valuations centered at x)

### Closed immersion of algebraic stacks

A morphism of algebraic stacks is a closed immersion if it is representable and every base change by a scheme is a closed immersion of algebraic spaces. Equivalently its source is a closed substack cut out by a quasi-coherent ideal in the structure sheaf of the target.

Built on: Quasi-coherent sheaf; Representable morphism of stacks.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StackPointsAndResidualGerbes §0.3](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same); [StackPointsAndResidualGerbes §0.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StackPointsAndResidualGerbes) (same).  
Needed by 4 papers (not checked):

- [Jarod Alper, Jack Hall, David Rydh, *A Luna étale slice theorem for algebraic stacks*, Annals of Mathematics 191 (2020), no. 3](https://doi.org/10.4007/annals.2020.191.3.1): as Closed immersion of stacks (closed substacks and gerbes)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Closed immersion (algebraic spaces and ind-object transitions)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Closed immersion (closed immersions of schemes, and of a k-variety into a formal W(k)-scheme in a frame)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Closed immersion (schemes and toric stacks)

### Cofiber

Also: Homotopy cofiber; Derived cofiber; Derived mapping cone.  
In a pointed infinity-category admitting the required pushout, the cofiber of f:X→Y is Y⨿_X0. Dually its fiber is 0×_Y X; in a stable category these fit in the standard fiber/cofiber sequence, and for cochain complexes cofib(f)=Cone(f) with no extra shift.

Built on: Limit in an infinity category; Stable infinity-category.  
Tau Ceti roadmaps: roadmaps define the cases these papers need (two readings).  
Needed by 4 papers (not checked):

- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Cofiber (stable infinity-categories)
- [Benjamin Antieau, Akhil Mathew, Matthew Morrow and Thomas Nikolaus, *On the Beilinson fiber square*, Duke Mathematical Journal (2022)](https://math.uchicago.edu/~amathew/): as Homotopy cofiber (stable categories of spectra and complexes)
- [Tony Feng, Soren Galatius, Akshay Venkatesh, *The Galois action on symplectic K-theory*, Inventiones Mathematicae (2022)](https://link.springer.com/journal/222/volumes-and-issues/230-1): as Homotopy cofiber (stable mapping cones for Moore spectra and telescopes)
- [Veronika Ertl, Alberto Vezzani, *Berthelot’s conjecture via homotopy theory*, Duke Mathematical Journal 174 (2025), no. 18](https://doi.org/10.1215/00127094-2025-0021): as Cofiber (cofiber in a pointed stable ∞-category, used for the reduced motive of G_m)

### Crystal of modules

Also: Crystal.  
A crystal of modules on a crystalline site is a sheaf E of modules over its structure sheaf such that every morphism of divided-power thickenings induces an isomorphism from the pullback of the target evaluation to the source evaluation. It is finite locally free if each evaluation E_T is a finite locally free O_T-module, with the same pullback compatibility.

Built on: Crystalline site; Vector bundle.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (two readings). Places: [CrystallineCohomology §CR.1.2 Crystals, isocrystals and F-crystals](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/CrystallineCohomology) (same).  
Status of the work: defined in CrystallineCohomology §CR.1.2.  
Needed by 4 papers (checked):

- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Crystal (finite locally free crystals on the big crystalline site)
- [Marco D’Addezio, *Parabolicity conjecture of F-isocrystals*, Annals of Mathematics 198 (2023), no. 2](https://annals.math.princeton.edu/2023/198-2/p03): as Crystal (coherent crystals on the absolute crystalline site)
- [Hélène Esnault, Michael Groechenig, *Rigid connections and F-isocrystals*, Acta Mathematica (2020)](https://archive.ymsc.tsinghua.edu.cn/pacm_journal?journal=Acta+Mathematica&volume=225&year=2020): as Crystal (finite-type module crystals and compatible Witt-level systems)
- [Haoyang Guo, Emanuel Reinecke, *A prismatic approach to crystalline local systems*, Inventiones Mathematicae (2024)](https://link.springer.com/journal/222/volumes-and-issues/236-1): as Crystal (coherent crystalline module crystals; derived prismatic analogue also mentioned)

### Derived stack

Also: Derived Artin stack; Higher derived stack; Derived algebraic stack.  
A derived stack over a field k of characteristic zero is an étale (or fppf) sheaf of spaces on connective commutative dg k-algebras (equivalently simplicial commutative k-algebras); it is a derived Artin stack if it has a smooth surjective atlas by derived schemes with suitably representable diagonals. Its classical truncation t_0 restricts to discrete algebras; derived zero loci and fibre products are homotopy limits.

Built on: Commutative differential graded algebra; Derived scheme; Algebraic stack; Infinity-categorical sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings).  
Status of the work: planned for QuasicoherentSheavesOnPrestacks, after §3.1.  
Needed by 4 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Derived stack (over C; classical truncation and derived zero loci)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Derived stack (derived Artin 1-stacks over C, classical truncation, derived zero loci)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Derived prestack (derived prestacks: arbitrary functors from connective derived commutative k-algebras to spaces (descent not required); derived stacks when descent holds)
- [Tony Feng, Zhiwei Yun, Wei Zhang, *Modularity of higher theta series I: cohomology of the generic fiber*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.27): as Derived algebraic stack (locally finite type over k; derived moduli of Hermitian shtuka data)

### Dimension of an algebraic stack

For a locally finite-type algebraic stack X over a field, a smooth atlas U→X and a point u over x define dim_x X=dim_u U−dim_u(U_x), using the relative dimension of the smooth atlas. This is independent of the atlas; the dimension of X is the supremum of its local dimensions. Stabilizer directions are subtracted, so for a smooth group G one has dim BG=−dim G.

Built on: Algebraic stack; Classifying stack.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [VirtualFundamentalClass §0.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VirtualFundamentalClass) (same).  
Status of the work: planned for SchemeAndStackFoundations, after §0.25.  
Needed by 4 papers (not checked):

- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Dimension of an algebraic stack (local and total dimension of finite-type Higgs algebraic stacks)
- [Xinwen Zhu, *Affine Grassmannians and the geometric Satake in mixed characteristic*, Annals of Mathematics 185 (2017), no. 2](https://annals.math.princeton.edu/2017/185-2/p02): as Dimension of an ind-perfect algebraic space (dimension of pfp perfect algebraic spaces and supremum over closed stages of ind-perfect spaces)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Dimension of an algebraic stack (smooth stacks such as Bun_G, dimension (g−1)dim G possibly negative)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Dimension (Krull dimension of varieties and dim[X/G]=dim X−dim G for toric stacks; codimension of closed toric substacks)

### Euler pairing

Also: Euler form; χ(E,F); Mukai pairing (up to sign).  
For objects E,F of a k-linear triangulated or dg category with ⊕_iExt^i(E,F) finite-dimensional, χ(E,F)=∑_i(−1)^idim_kExt^i(E,F), where Ext^i(E,F)=Hom(E,F[i])=H^iRHom(E,F). It is bilinear on K_0, and on a smooth projective variety equals ∫ch(E)^∨ch(F)td(X) by Hirzebruch–Riemann–Roch.

Built on: Derived Hom.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [DGAInfinity §10.2 The Euler pairing](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower); [DGAInfinity §9.5 Hochschild homology, Chern characters and the Hirzebruch–Riemann–Roch theorem](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/DGAInfinity) (narrower).  
Status of the work: planned for GrothendieckEulerForms, after §5.5.  
Needed by 4 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Euler pairing (dg categories with finite total Ext, geometric objects via derived global Hom)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Euler pairing (Ext groups of objects of dg/derived categories of K3 and abelian surfaces)
- [Arkadij Bojko, Woonam Lim, Miguel Moreira, *Virasoro constraints for moduli of sheaves and vertex algebras*, Inventiones mathematicae 236 (2024), no. 1](https://doi.org/10.1007/s00222-024-01245-5): as Euler pairing (χ(v,w)=∫ch(v^∨)ch(w)td(X) on K^0_sst of a smooth projective variety, its symmetrization χ_sym, and the pair version χ^pa)
- [Fabian Haiden, *3-d Calabi–Yau categories for Teichmüller theory*, Duke Mathematical Journal 173 (2024), no. 2](https://doi.org/10.1215/00127094-2023-0016): as Euler form (proper 3CY categories, matched with the charge lattice Γ)

### Evaluation map

For the moduli stack of stable maps to X, the i-th evaluation map sends (C,s₁,…,s_n,f) to f(s_i). On families it is the composite of the universal marking section with the universal target map.

Built on: Moduli stack of stable maps; Stable map.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [StableReduction §Layer 10](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReduction) (same); [GromovWittenTheory §Conventions](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/GromovWittenTheory) (narrower); [AnalyticStableMaps §11.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AnalyticStableMaps) (narrower).  
Needed by 4 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Evaluation map (marked stable maps to the quintic)
- [Aitor Iribar López, *Noether-Lefschetz cycles on the moduli space of abelian varieties*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10018): as Evaluation and stabilization morphisms (evaluation into the stabilized universal elliptic target on log stable-map moduli, with the companion forgetful map ft)
- [Tom Coates, Alexander Givental, Hsian-Hua Tseng, *Virasoro Constraints for Toric Bundles*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.2): as Evaluation map (general)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Evaluation map (evaluation at markings on quasimap moduli and at ∞ on vertex spaces)

### Generically finite rational map

Also: Finite rational map.  
A dominant rational map f:X⇢Y of integral varieties is generically finite if the induced extension k(X)/f*k(Y) is finite. Its degree is that field-extension degree, including inseparable degree, and no everywhere-defined finite morphism is required.

Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (three readings). Places: [AdicCoefficientsAndComparisonsPartII §0.3 Alterations of noetherian schemes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AdicCoefficientsAndComparisonsPartII) (narrower); [SchemeAndStackFoundations §4.16 Alterations](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: defined in DynamicalDegreesOfRationalMaps §1.1.  
Needed by 4 papers (not checked):

- [David Masser, Umberto Zannier, *Abelian varieties isogenous to no Jacobian*, Annals of Mathematics 191 (2020), no. 2](https://doi.org/10.4007/annals.2020.191.2.7): as Generically finite map (rational covers of A_g)
- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as Generically finite morphism (maximally dominating morphisms of possibly reducible noetherian schemes)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Generically finite morphism (morphisms of varieties finite over a dense open of the target; alterations)
- [Karl Christ, Xiang He, Ilya Tyomkin, *The irreducibility of Hurwitz spaces and Severi varieties on toric surfaces*, Inventiones mathematicae 246 (2026), no. 1](https://doi.org/10.1007/s00222-026-01430-8): as Covering of the projective line of degree d (finite (automatically flat) morphisms C→P¹ of degree d from smooth proper curves over an algebraically closed field; degree = rank of φ_*O_C = function-field degree)

### Geometric quotient by a group scheme

A geometric quotient of an algebraic space X by a group scheme G is a topological quotient q:X→Z for which O_Z→(q_*O_X)^G is an isomorphism. The invariant subsheaf is defined by the equalizer of pullbacks along the action and projection; use the stated local-finite-type and universal-submersiveness convention for the topological quotient.

Built on: Topological quotient by a group scheme; Invariant ring.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.17](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (wider).  
Needed by 4 papers (not checked):

- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as Geometric quotient by a group scheme (general)
- [Pavel Galashin, Thomas Lam, *Positroids, knots, and q,t-Catalan numbers*, Duke Mathematical Journal 173 (2024), no. 11](https://doi.org/10.1215/00127094-2023-0049): as Geometric quotient (free action of a torus T on an open positroid variety, with smooth affine quotient)
- [Gergely Bérczi, Frances Kirwan, *Moment maps and cohomology of non-reductive quotients*, Inventiones mathematicae 235 (2024), no. 1](https://doi.org/10.1007/s00222-023-01218-0): as Geometric quotient (Mumford geometric quotient of a variety by a linear algebraic group (fibres are orbits, invariant functions, separation of closed invariant sets), affine quotient morphism)
- [Yusuke Nakamura, Kohsuke Shibata, *A counterexample to the PIA conjecture for minimal log discrepancies*, Duke Mathematical Journal 175 (2026), no. 10](https://doi.org/10.1215/00127094-2025-0057): as Quotient variety (finite group acting on a variety covered by invariant affines; locally Spec R^G)

### Gerbe

A gerbe on a site is a stack in groupoids that is locally nonempty and in which every two objects are locally isomorphic. For an abelian sheaf A, an A-banding identifies the automorphism sheaf of each object with A compatibly with pullback and conjugation. A banded gerbe is neutral if it has a global object, equivalently a band-preserving equivalence with BA; its equivalence class lies in H^2 of A.

Built on: Classifying stack.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [AlgebraicModuliForArithmeticGeometry §4.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [AlgebraicModuliForArithmeticGeometry §4.2](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same).  
Needed by 4 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Gerbe (etale μ_r- and G_m-banded gerbes and splittings)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Gerbe (commutative banded gerbes from central rigidification)
- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Gerbe (G_m-gerbe X^s/GL_N→M^s over the simple-object locus)
- [Denis Nesterov, *Quasimaps to moduli spaces of sheaves*, Forum of Mathematics, Pi 13 (2025)](https://doi.org/10.1017/fmp.2025.3): as Gerbe (G_m-banded gerbe given by the rigidification map of the sheaf stack)

### Gluing morphism of stable curves

Given a stable graph with labeled legs and vertex genera, the gluing morphism ∏_v M̄_{g_v,n_v}→M̄_{g,n} identifies the two marked sections assigned to each edge to form a node. Permutations preserving the graph data act on this product, and graph-sum formulas divide by the order of that automorphism group.

Built on: Moduli stack of stable curves; Stable pointed curve.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [StableReductionPartII §3.1 Separating clutching morphism](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same); [StableReductionPartII §3.2 Nonseparating clutching morphism](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (same); [StableReductionPartII §3.5 Stable one-edge boundary types](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/StableReductionPartII) (narrower).  
Status of the work: planned for StableReductionPartII, after §3.5.  
Needed by 4 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Gluing morphism (boundary gluing in CohFT graph sums)
- [Samir Canning, Hannah Larson, Sam Payne, *Extensions of tautological rings and motivic structures in the cohomology of the moduli spaces of stable curves*, Forum of Mathematics, Pi (2024)](https://www.cambridge.org/core/journals/forum-of-mathematics-pi/volume/F8892C4B042F5A303D4C4571F67D5E34?pageNum=2): as Clutching morphism (separating and nonseparating clutching maps)
- [Samir Canning, Dragos Oprea, Rahul Pandharipande, *Tautological and non-tautological cycles on the moduli space of Abelian varieties*, Inventiones mathematicae 242 (2025), no. 3](https://doi.org/10.1007/s00222-025-01367-4): as Gluing and forgetful morphisms (gluing (clutching) maps; the entry also lists the forgetful maps, which are the canonical 'Stabilization morphism')
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Clutching morphism (separating and nonseparating clutching maps and the general gluing map ξ_Γ of a stable graph)

### Good moduli space

Also: Alper good moduli space.  
A quasi-compact quasi-separated morphism π:X→Y from an algebraic stack to an algebraic space is a good moduli space if π_* is exact on quasi-coherent sheaves and O_Y→π_*O_X is an isomorphism.

Built on: Algebraic stack; Sheaf on an algebraic stack; Morphism of algebraic spaces.  
Tau Ceti roadmaps: roadmaps define a narrower notion than these papers need (two readings).  
Status of the work: planned for SchemeAndStackFoundations, after §1.22a.  
Needed by 4 papers (not checked):

- [Ben Davison, *Purity and 2-Calabi–Yau categories*, Inventiones mathematicae 238 (2024), no. 1](https://doi.org/10.1007/s00222-024-01279-9): as Good moduli space (Artin stacks locally of finite type over C)
- [Matthew Satriano, Jeremy Usatine, *Crepant resolutions of log-terminal singularities via Artin stacks*, Duke Mathematical Journal 173 (2024), no. 18](https://doi.org/10.1215/00127094-2024-0021): as Good moduli space (general)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Good moduli space (general)
- [Tudor Padurariu, Yukinobu Toda, *Quasi-BPS categories for K3 surfaces*, Forum of Mathematics, Pi 14 (2026)](https://doi.org/10.1017/fmp.2025.10021): as Good moduli space (general (moduli stacks of semistable objects))

### Good reduction of an abelian variety

An abelian variety over the fraction field K of a discrete valuation ring R has good reduction over R if it extends to an abelian scheme over R. At a finite place of a number field this is applied over the local valuation ring or its completion, without a field extension; allowing an extension defines potential good reduction.

Built on: Abelian scheme.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [NeronModelsAndSemistableAbelianVarieties §1.8](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/NeronModelsAndSemistableAbelianVarieties) (same).  
Status of the work: left out: the same notion is already defined or planned elsewhere.  
Needed by 4 papers (checked):

- [Brian Lawrence, Will Sawin, *The Shafarevich conjecture for hypersurfaces in abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.1): as Good reduction of an abelian variety (finite primes and outside a finite set S)
- [Mark Kisin and Rong Zhou, *Independence of ℓ for Frobenius conjugacy classes attached to abelian varieties*, Annals of Mathematics 202 (2025), no. 3](https://doi.org/10.4007/annals.2025.202.3.3): as Good reduction of an abelian variety (finite places of a number field)
- [Benson Farb, Mark Kisin and Jesse Wolfson, *Essential dimension via prismatic cohomology*, Duke Mathematical Journal (2024)](https://people.math.harvard.edu/~kisin/preprints.html): as Good reduction (smooth proper varieties over C admitting a smooth proper model for some p-adic valuation)
- [Peter Scholze, *Berkovich Motives*, Journal of the American Mathematical Society (2026)](https://people.mpim-bonn.mpg.de/scholze/papers.html): as Good reduction (smooth projective varieties over a nondiscretely valued field)

### Griffiths transversality

A local system L on a complex manifold gives a holomorphic bundle L⊗O with flat connection ∇(s⊗f)=s⊗df for locally constant s. A decreasing holomorphic filtration F is Griffiths transverse if ∇F^p⊂F^{p−1}⊗Ω¹ for every p.

Built on: Holomorphic differential form.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [ShimuraData §3.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same); [ShimuraData §3.6](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/ShimuraData) (same).  
Needed by 4 papers (not checked):

- [Gregorio Baldi and Emmanuel Ullmo, *Special subvarieties of non-arithmetic ball quotients and Hodge theory*, Annals of Mathematics 197 (2023), no. 1](https://doi.org/10.4007/annals.2023.197.1.3): as Flat holomorphic connection and Griffiths transversality (flat bundles underlying variations of Hodge structure)
- [Benjamin Bakker, Bruno Klingler, Jacob Tsimerman, *Tame topology of arithmetic quotients and algebraicity of Hodge loci*, Journal of the American Mathematical Society (2020)](https://www.math.toronto.edu/jacobt/): as Griffiths transversality (integral polarized pure variations)
- [Gregorio Baldi, Bruno Klingler, Emmanuel Ullmo, *On the distribution of the Hodge locus*, Inventiones mathematicae 235 (2024), no. 2](https://doi.org/10.1007/s00222-023-01226-0): as Griffiths transversality (Hodge filtration of an integral polarizable variation)
- [Aaron Landesman, Daniel Litt, *Geometric local systems on very general curves and isomonodromy*, Journal of the American Mathematical Society 37 (2024), no. 3](https://doi.org/10.1090/jams/1038): as Griffiths transversality (Simpson's bigraded form: D maps V^{p,q} into A^{1,0}(V^{p,q}⊕V^{p−1,q+1})⊕A^{0,1}(V^{p,q}⊕V^{p+1,q−1}))

### Grothendieck trace

Also: Duality trace.  
For a proper morphism f in Grothendieck duality, the trace is the counit Rf_*f^!→id. After identifying compatible dualizing complexes and taking the canonical cohomology sheaves it gives the dualizing-sheaf trace, with tensor and divisor twists where defined; this includes finite inseparable morphisms.

Built on: Exceptional inverse image; Dualizing complex; Dualizing sheaf.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [SchemeAndStackFoundations §2.21 Dualising complexes](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [SchemeAndStackFoundations §2.19 The right adjoint of pushforward and the upper shriek functor](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [JacobianChallenge §B.2 Serre duality through the trace](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/JacobianChallenge) (narrower); [EtaleDualityAndPerverseSheaves §The trace morphism `Tr_f : R^{2d}f_!f^*F(d) → F`.](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EtaleDualityAndPerverseSheaves) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §2.21.  
Needed by 4 papers (not checked):

- [Bhargav Bhatt, Linquan Ma, Zsolt Patakfalvi, Karl Schwede, Kevin Tucker, Joe Waldron, Jakub Witaszek, *Globally +-regular varieties and the minimal model program for threefolds in mixed characteristic*, Publications Mathématiques de l'IHÉS (2023)](https://pmihes.centre-mersenne.org/volume/PMIHES_2023__138_/): as Grothendieck trace (proper generically finite maps and divisor-twisted canonical traces)
- [Enlin Yang and Yigeng Zhao, *Cohomological Milnor formula and Saito's conjecture on characteristic classes*, Inventiones Mathematicae (2025)](https://link.springer.com/journal/222/volumes-and-issues/240-1): as Proper pushforward in dualizing cohomology (proper trace pushforward in étale dualizing cohomology, including compatible supported defect classes)
- [Jefferson Baudin, *A Grauert–Riemenschneider vanishing theorem for Witt canonical sheaves*, Inventiones mathematicae 246 (2026), no. 3](https://doi.org/10.1007/s00222-026-01441-5): as Cartier operator (trace of the finite Frobenius on W_nX: the Cartier operator C:F_*W_nω^•_X→W_nω^•_X adjoint to W_nω^•_X≅F^!W_nω^•_X)
- [Joakim Færgeman, Sam Raskin, *Non-vanishing of geometric Whittaker coefficients for reductive groups*, Journal of the American Mathematical Society 38 (2025), no. 4](https://doi.org/10.1090/jams/1051): as Serre trace (Serre-duality trace H¹(X,Ω¹_X)→k of a smooth geometrically connected projective curve)

### Inertia stack

For a stack X, its inertia is I_X=X×_{X×X}X, using the diagonal twice, with objects (x,g) where g is an automorphism of x. A morphism f:(x,g)→(y,h) satisfies fg=hf. For a finite constant group Γ acting on Y, it decomposes as the disjoint union of [Y^γ/C_Γ(γ)] over conjugacy classes.

Built on: Algebraic stack; Fiber product of stacks; Quotient stack; Fixed-point subscheme.  
Tau Ceti roadmaps: a roadmap defines it in the generality these papers need (one reading). Places: [SchemeAndStackFoundations §1.20](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (same); [AlgebraicModuliForArithmeticGeometry §4.5](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (same); [VStackSheavesAndLisseCategoriesPartII §8.11](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/VStackSheavesAndLisseCategoriesPartII) (narrower).  
Needed by 4 papers (not checked):

- [Michael Groechenig, Dimitri Wyss, Paul Ziegler, *Mirror symmetry for moduli spaces of Higgs bundles via p-adic integration*, Inventiones Mathematicae (2020)](https://link.springer.com/article/10.1007/s00222-020-00957-8): as Inertia stack (inertia of finite quotient stacks and its fixed-locus sectors)
- [Michael Groechenig, Dimitri Wyss and Paul Ziegler, *Geometric stabilisation via p-adic integration*, Journal of the American Mathematical Society (2020)](https://www.ams.org/journals/jams/2020-33-03/S0894-0347-2020-00948-1/viewer/): as Inertia stack (general stack inertia)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Relative inertia (relative inertia X x_{X x_Y X} X of a morphism of stacks; finite relative inertia)
- [Dan Abramovich, Michael Temkin, Jarosław Włodarczyk, *Relative desingularization and principalization of ideals*, Publications mathématiques de l'IHÉS 144 (2026)](https://doi.org/10.5802/pmihes.29): as Relative inertia (relative inertia I_{X/S} of DM stacks; action of relative stabilizers on characteristic monoids)

### Invertible sheaf

Also: Line bundle.  
An invertible sheaf on a ringed space, scheme, or algebraic stack is an O-module locally free of rank one. On a stack the descent data include the stabilizer action on each fiber, which is not discarded by passing to a coarse space.

Built on: Vector bundle.  
Tau Ceti roadmaps: roadmaps cover some of the cases these papers need and not others (two readings). Places: [AlgebraicModuliForArithmeticGeometry §7.7](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/AlgebraicModuliForArithmeticGeometry) (narrower); [EquivariantIntersectionTheory §1.4](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower); [EquivariantIntersectionTheory §1.1](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/EquivariantIntersectionTheory) (narrower).  
Status of the work: planned for SchemeAndStackFoundations, after §1.22.  
Needed by 4 papers (not checked):

- [Huai-Liang Chang, Shuai Guo, Jun Li, *Polynomial structure of Gromov–Witten potential of quintic 3-folds*, Annals of Mathematics 194 (2021), no. 3](https://doi.org/10.4007/annals.2021.194.3.1): as Invertible sheaf (line bundles on possibly twisted curves)
- [Daniel Halpern-Leistner, Andres Fernandez Herrero, Trevor Jones, Ritvik Ramkumar, *Projectivity of the moduli of equidimensional branchvarieties*, Duke Mathematical Journal 175 (2026), no. 3](https://doi.org/10.1215/00127094-2025-0032): as Line bundle on a stack (invertible sheaves on algebraic stacks via smooth-site descent; Pic of a stack)
- [Andrew Hanlon, Jeff Hicks, Oleg Lazarev, *Resolutions of toric subvarieties by line bundles and applications*, Forum of Mathematics, Pi 12 (2024)](https://doi.org/10.1017/fmp.2024.21): as Line bundle (line bundles on quotient stacks [X/G], i.e. G-linearized line bundles on X)
- [Nitin Kumar Chidambaram, Elba Garcia-Failde, Alessandro Giacchetto, *Relations on \(\overline{\mathcal{M}}_{g,n}\) and the negative \(r\)-spin Witten conjecture*, Inventiones mathematicae 241 (2025), no. 3](https://doi.org/10.1007/s00222-025-01351-y): as Line bundle (line bundles on DM stacks and universal curves, with duals and tensor powers)

### J-2 ring

Also: J2 ring.  
A ring R satisfies J-2 if the regular locus of Spec A is open for every finitely generated R-algebra A. In the usual excellence theory R is assumed noetherian; the displayed predicate itself can also be stated without that extra assumption.

Tau Ceti roadmaps: stated in less generality than the definition above, enough for these papers (two readings). Places: [SchemeAndStackFoundations §0.21](https://github.com/TauCetiProject/TauCetiRoadmap/tree/main/TauCetiRoadmap/SchemeAndStackFoundations) (narrower).  
Status of the work: defined in SchemeAndStackFoundations §0.21.  
Needed by 4 papers (not checked):

- [Michael Temkin, *Tame distillation and desingularization by p-alterations*, Annals of Mathematics 186 (2017), no. 1](https://annals.math.princeton.edu/2017/186-1/p03): as J-2 ring (general)
- [Jakub Witaszek, *Keel's base point free theorem and quotients in mixed characteristic*, Annals of Mathematics 195 (2022), no. 2](https://annals.math.princeton.edu/2022/195-2/p04): as J-2 ring (noetherian rings in the excellent-scheme setting)
- [Amnon Neeman, *Bounded $t$-structures on the category of perfect complexes*, Acta Mathematica 233 (2024), no. 2](https://doi.org/10.4310/acta.2024.v233.n2.a2): as J-2 ring (noetherian rings)
- [Jakub Witaszek, *Relative semiampleness in mixed characteristic*, Duke Mathematical Journal 173 (2024), no. 9](https://doi.org/10.1215/00127094-2023-0053): as J-2 ring (noetherian rings)
