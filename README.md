# Managed Autonomy of AI: An Open Engineering Standard for Admission to Processes

**Contour, supervision, and manageability gates G = C·I·O·T**

Open engineering standard · Edition 2.1 (31 December 2026) · Original language: Russian

**Authors:** Konstantin V. Lebedkov, Elena D. Lebedykova, Roman K. Lebedkov

---

## What this is

The standard answers a practical question: when can an AI system be allowed to work in a process without step-by-step human control, and on what grounds?

Its answer is that manageability is a property of the **contour** around the system — the externally specified set of admissible trajectories, independent supervision, and the ability to stop — rather than a property of the trained model. Four conditions are checked independently:

- **C** — externally specified contour and complete mediation;
- **I** — invariance (the contour holds under the system's actions);
- **O** — independent observability, including owner-attested independence of observation from the agent (K2) and journal completeness;
- **T** — finite revocability: the safe stop time is measured and bounded by a class-specific limit.

The admission gate is `G = C · I · O · T`; the index `U = A · G` combines the gate with the share of decisions made without an operator (`A`). `U` is an index of retained managed autonomy, not a probability of safety. The K2 evidence scale (K2-0 … K2-3) is unchanged from edition 1.7. Edition 2.1 adds section 4a on multi-component contours: non-interference (N1–N4), gate composition G_contour = ∧ G_i, supervision levels L0–L3, and the weak-supervisor limitation.

The standard states its limits explicitly: it does **not** formally prove semantic alignment of open neural networks in the general case, does **not** guarantee prevention of global catastrophic risks, and its numerical example comes from a single illustrative contour (N = 1). Some thresholds are conventions and are marked as such. It is not a certification and not a "recognized theory".

## Status and versions

- **Edition 2.1 (31 Dec 2026) — current.** DOI [10.5281/zenodo.25811607](https://doi.org/10.5281/zenodo.25811607). Adds section 4a "Multi-component contour and supervision": non-interference (N1–N4), gate composition, supervision levels L0–L3, weak-supervisor limitation. Core content, gates `G = C·I·O·T`, index `U = A·G` and the K2 scale are unchanged.
- **Edition 2.0 (29 Dec 2026) — archived edition of the standard.** DOI [10.5281/zenodo.25766215](https://doi.org/10.5281/zenodo.25766215) (concept DOI [10.5281/zenodo.25730153](https://doi.org/10.5281/zenodo.25730153)). The text is repositioned from a working paper to an open engineering standard for admission of AI systems to processes. Core content, gates `G = C·I·O·T`, index `U = A·G` and the K2 scale (K2-0 … K2-3) are preserved from edition 1.7.
- **Edition 1.7 (27 Dec 2026) — archived theoretical core.** DOI [10.5281/zenodo.25730154](https://doi.org/10.5281/zenodo.25730154); the PDF is kept in this repository as `codemus-theory-1.7.pdf`.

See [CHANGELOG.md](CHANGELOG.md) for the changes.

## Read

- Landing page: <https://codemus.ru/theory>
- Full text (HTML): <https://codemus.ru/theory/manuscript>
- PDF, edition 2.1: <https://codemus.ru/downloads/codemus-theory-2.1.pdf>
- Archive, edition 2.0 PDF: <https://codemus.ru/downloads/codemus-theory-2.0.pdf>
- Archive, edition 1.7 PDF: <https://codemus.ru/downloads/codemus-theory-1.7.pdf>
- Journal of changes: <https://codemus.ru/theory/changelog>

The text includes an English abstract (`Abstract`) alongside the Russian text.

## Contents

The consolidated text has 21 sections, including:

1. Problem statement and scope
2. Object, subject, and boundaries
3. Core of the standard: four conditions
4. Formal model; 4a. Multi-component contour and supervision (non-interference, gate composition, supervision levels, weak supervisor)
5. Conditional propositions and consequences (T-INV, T-SELF, T-OTZ) and a summary of the mathematical core
6. Difference from related approaches and novelty
7. Predictions and refutability
8. Empirical verification programme
9. Applicability and limitations
10. Related work, threats to validity, reproducibility
11. Conflict of interest, citation, claims, conclusion

## How to cite

```bibtex
@misc{lebedykov2026standard,
  author       = {Лебедьков, К. В. and Лебедькова, Е. Д. and Лебедьков, Р. К.},
  title        = {Управляемая автономия ИИ: открытый инженерный стандарт допуска к процессам},
  year         = {2026},
  month        = dec,
  howpublished = {Кодемус. Открытый инженерный стандарт, ред. 2.1},
  url          = {https://codemus.ru/theory},
  doi          = {10.5281/zenodo.25811607},
  note         = {PDF: https://codemus.ru/downloads/codemus-theory-2.1.pdf; редакция 2.0: doi:10.5281/zenodo.25766215; архивная рабочая редакция 1.7: doi:10.5281/zenodo.25730154}
}
```

A `CITATION.cff` file is included in this repository for GitHub's citation widget.

## Contact

Engineering studio Codemus (Кодемус), Orenburg, Russia — <https://codemus.ru> · hello@codemus.ru
