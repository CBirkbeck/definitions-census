# Definitions needed to state recent theorems

A list of 8,235 mathematical definitions that are needed to state the main theorems of 872 research
papers, sorted by area, each with the papers that need it.

**Browse and search:** https://cbirkbeck.github.io/definitions-census/

In this repository: [`areas/`](areas/README.md) has the list by area, [`papers.md`](papers.md) the papers, and
[`data/`](data) the same content as JSON.

| Area | Definitions | Needed by two or more papers |
|---|---|---|
| Number theory | 2,013 | 867 |
| Geometry & topology | 1,633 | 478 |
| Algebraic geometry | 1,332 | 372 |
| Probability, combinatorics, dynamics & logic | 1,232 | 242 |
| Algebra, representation theory & homotopy theory | 1,101 | 295 |
| Analysis & PDE | 924 | 193 |
| **All** | **8,235** | **2,447** |

## What is in the list

- **The papers.** 872 papers (853 of them from 2016 or later; the oldest is from 1974): Inventiones mathematicae (257), Duke Mathematical Journal (188), Annals of Mathematics (182), Forum of Mathematics, Pi (95), Journal of the American Mathematical Society (74), Publications mathématiques de l'IHÉS (39), Acta Mathematica (25), preprints (arXiv) (7), and 5 from other journals or preprints.
  582 of them are articles of 2024 to 2026 from seven journals (Acta Mathematica, Annals of Mathematics, Duke Mathematical Journal, Forum of Mathematics Pi, Inventiones Mathematicae, Journal of the American Mathematical Society, Publications mathématiques de l'IHÉS), taken from the journals' tables of contents and read in an open copy, in all areas of mathematics. The others are 70 Annals papers of 2020 to 2026 read earlier and 220 papers chosen for their bearing on number theory and arithmetic geometry. [`papers.md`](papers.md) lists them all with links.
- **The definitions.** For each paper the main theorems were identified, and every notion needed to state them was
  recorded when the Lean library Mathlib, together with the Tau Ceti library, lacks it or has it only in part, according
  to a first automated check. So elementary notions that are already formalised (a group, a manifold, a scheme) do not
  appear. The same notion met in several papers is one entry.
- **Each entry** has a name, other names in use, an area, a definition, the notions it is built on, and the papers
  that need it, with the name and the case in which each paper uses it.

## Which definitions the Tau Ceti roadmaps already contain

The [Tau Ceti roadmaps](https://github.com/TauCetiProject/TauCetiRoadmap) are plans for formalising areas of
mathematics, and many of them define notions of this list. For 8,235 entries the list says whether a roadmap
defines the notion and where, with a link to the roadmap and the section number. 6,435 of these comparisons rest
on two or more readings; the other 1,771 rest on a single reading, and say so. 6,413 entries were read
once more without the earlier verdict. A finding of that reading that a roadmap defines the notion, in full or
for some of the cases, counts only when another reading agrees with it: the earlier one, or a further reading by a
different reader. Where two readings disagreed, a third decided, and an entry on which no two readings agree is listed
as not settled. For these entries the table counts the latest outcome. An entry is also counted as covered when a
section written for it has been merged into the roadmaps; 29 entries are covered in this way.

Roadmap comparison last updated: 16 December 2026.

| Outcome | Entries |
|---|---|
| A roadmap defines it, in the generality or for the cases these papers need | 3,025 |
| Roadmaps define a narrower notion than these papers need, or cover only some of their cases | 2,028 |
| Not settled (one reader finds the roadmaps' notion too narrow, two readers disagree, or the place is unconfirmed) | 16 |
| No roadmap defines it | 3,166 |
| Not compared with the roadmaps | 0 |

Beside each place the list says whether the roadmap's notion is the same as, narrower than or wider than the entry.
An entry can be covered although every place listed is narrower: the places together cover the cases these papers use,
and the entry says so (521 entries). A single reading is less reliable than two: among the entries read twice,
the second reader changed the first reader's verdict on roadmap coverage in a noticeable share of cases.

## What is being done about the gaps

Each entry shows the status of the work on it, where there is one:

| Status of the work | Entries |
|---|---|
| Found defined in a roadmap on `main` after all | 1,132 |
| Being added to an existing roadmap, in an open pull request | 83 |
| In a new roadmap that an open pull request adds | 194 |
| Planned for a new roadmap that is in preparation | 83 |
| Planned for a proposed new roadmap | 1,064 |
| Planned for an existing roadmap | 3,650 |
| Left out: the same notion is defined or planned elsewhere, it is specific to one paper, or the Lean libraries have it | 89 |
| No status: found defined only at places not on `main` | 75 |
| No status: covered for some of the cases or not settled, and not in the plan | 14 |

- **Sections added to existing roadmaps.** Where an existing roadmap is the natural home of a definition, the
  definition becomes a section of that roadmap, with a few basic checks; open pull requests do this for
  0 entries in geometric analysis ([#6212](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6212)), 32 in arithmetic geometry
  ([#6292](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6292)) and 51 in dynamics and ergodic theory ([#6303](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6303)).
- **New "dictionary" roadmaps.** Where no roadmap is the natural home, a new roadmap states the definitions of one
  subject, each with a few basic checks and nothing else; 13 have open pull requests
  ([#6314](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6314) LengthSpacesAndPointedLimitsDictionary, [#6318](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6318) LanglandsParametersAndPacketsDictionary, [#6329](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6329) MeanCurvatureFlowDictionary, [#6372](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6372) CoarseGeometryOfGroupsDictionary, [#6376](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6376) HigherTeichmullerTheoryDictionary, [#6414](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6414) PolyhedralAndCubicalComplexesDictionary, [#6433](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6433) EmbeddedContactHomologyDictionary, [#6444](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6444) KPZUniversalityClassDictionary, [#6482](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6482) MinimalModelProgramDictionary, [#6530](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6530) FluidInterfacesAndBoundaryLayersDictionary, [#6552](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6552) WrappedFukayaCategoriesDictionary, [#6567](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6567) TensorTriangularGeometryDictionary, [#6633](https://github.com/TauCetiProject/TauCetiRoadmap/pull/6633) MotivicHomotopyAndCobordismDictionary), and 5 more are in preparation.

In [`data/definitions.json`](data/definitions.json) the field `plan` of an entry holds this status: `null` where none
applies, else an object with the keys that apply. `state` is `defined`, `adding`, `new-roadmap`, `in-preparation`,
`planned-new`, `planned` or `left-out`, in the order of the table; `roadmap` is the roadmap that defines the notion,
gains it or is planned for it, or the new roadmap; `section` is the section that defines it or is being added (for
`planned`, the section it is to follow; several are separated by commas); `pull` is the number of the pull request of
TauCetiProject/TauCetiRoadmap; `title` is the subject of a proposed new roadmap; `reason` says why an entry is left out.

## How it was made, and how far to trust it

The list was compiled with AI models reading open copies of the papers (arXiv, the publishers' open pages, the
authors' own pages). The definitions are restatements at the generality a textbook would give; they are not quotations
from the papers, and a paper's own definition may differ in conventions or generality.

- 693 entries were read a second time against the literature:
  547 were found correct, 138 were corrected (the corrected definition is the one
  shown), and 8 remain in doubt. Each entry says which.
- The other 7,542 entries have not been checked. Expect mistakes in hypotheses and generality, and in
  which paper needs what. The list is a map for finding what a body of recent work relies on, not a reference to cite.
- The six areas are coarse, and an entry sits in one area although it may be used in several.

## Feedback

Corrections and comments are welcome, as issues on this repository (a GitHub account is needed):

- On the [website](https://cbirkbeck.github.io/definitions-census/), each entry has a link "Report a problem with this entry", which opens an issue with the
  entry's name and link filled in.
- For anything else (a definition, a paper or an area that is missing; a comment on the list as a whole), open a
  [new issue](https://github.com/CBirkbeck/definitions-census/issues/new/choose).
