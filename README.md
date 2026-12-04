# Definitions needed to state recent theorems

A list of 3,337 mathematical definitions that are needed to state the main theorems of 290 research
papers, sorted by area, each with the papers that need it.

**Browse and search:** https://cbirkbeck.github.io/definitions-census/

In this repository: [`areas/`](areas/README.md) has the list by area, [`papers.md`](papers.md) the papers, and
[`data/`](data) the same content as JSON.

| Area | Definitions | Needed by two or more papers |
|---|---|---|
| Number theory | 1,838 | 752 |
| Algebraic geometry | 536 | 134 |
| Algebra, representation theory & homotopy theory | 400 | 92 |
| Geometry & topology | 278 | 57 |
| Analysis & PDE | 159 | 10 |
| Probability, combinatorics, dynamics & logic | 126 | 7 |
| **All** | **3,337** | **1,052** |

## What is in the list

- **The papers.** 290 papers (271 of them from 2016 or later; the oldest is from 1974): Annals of Mathematics (127), Inventiones Mathematicae (60), Forum of Mathematics, Pi (34), Journal of the American Mathematical Society (17), Duke Mathematical Journal (17), Publications Mathématiques de l'IHÉS (15), preprints (arXiv) (7), Acta Mathematica (5), and 8 from other journals or preprints. 70 of them are papers of the Annals of
  Mathematics from 2020 to 2026 in all areas; the other 220 were chosen for their bearing on number theory
  and arithmetic geometry, which is why that area dominates the list. [`papers.md`](papers.md) lists them all with links.
- **The definitions.** For each paper the main theorems were identified, and every notion needed to state them was
  recorded when the Lean library Mathlib, together with the Tau Ceti library, lacks it or has it only in part, according
  to a first automated check. So elementary notions that are already formalised (a group, a manifold, a scheme) do not
  appear. The same notion met in several papers is one entry.
- **Each entry** has a name, other names in use, an area, a definition, the notions it is built on, and the papers
  that need it, with the name and the case in which each paper uses it.

## Which definitions the Tau Ceti roadmaps already contain

The [Tau Ceti roadmaps](https://github.com/TauCetiProject/TauCetiRoadmap) are plans for formalising areas of
mathematics, and many of them define notions of this list. For 3,237 entries the list says whether a roadmap
defines the notion and where, with a link to the roadmap and the section number. 485 of these comparisons were
read twice; the other 2,752 rest on a single reading, and say so:

| Outcome | Entries |
|---|---|
| A roadmap defines it, in the generality or for the cases these papers need | 1,970 |
| Roadmaps define a narrower notion than these papers need, or cover only some of their cases | 576 |
| Not settled (one reader finds the roadmaps' notion too narrow, two readers disagree, or the place is unconfirmed) | 100 |
| No roadmap defines it | 591 |
| Not compared with the roadmaps | 100 |

Beside each place the list says whether the roadmap's notion is the same as, narrower than or wider than the entry.
A single reading is less reliable than two: among the entries read twice, the second reader changed the first
reader's verdict on roadmap coverage in a noticeable share of cases.

## How it was made, and how far to trust it

The list was compiled with AI models reading open copies of the papers (arXiv, the publishers' open pages, the
authors' own pages). The definitions are restatements at the generality a textbook would give; they are not quotations
from the papers, and a paper's own definition may differ in conventions or generality.

- 485 entries were read a second time against the literature:
  369 were found correct, 108 were corrected (the corrected definition is the one
  shown), and 8 remain in doubt. Each entry says which.
- The other 2,852 entries have not been checked. Expect mistakes in hypotheses and generality, and in
  which paper needs what. The list is a map for finding what a body of recent work relies on, not a reference to cite.
- The six areas are coarse, and an entry sits in one area although it may be used in several.

## Feedback

Corrections and comments are welcome, as issues on this repository (a GitHub account is needed):

- On the [website](https://cbirkbeck.github.io/definitions-census/), each entry has a link "Report a problem with this entry", which opens an issue with the
  entry's name and link filled in.
- For anything else (a definition, a paper or an area that is missing; a comment on the list as a whole), open a
  [new issue](https://github.com/CBirkbeck/definitions-census/issues/new/choose).
