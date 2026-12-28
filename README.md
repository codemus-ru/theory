# Theory of Managed Autonomy of AI

**Contour, supervision, and a manageability criterion**

Working paper · Edition 1.7 (27 December 2026) · Original language: Russian

**Authors:** Konstantin V. Lebedkov, Elena D. Lebedykova, Roman K. Lebedkov

---

## What this is

The theory addresses a practical question: when can an AI system be allowed to work in a process without step-by-step human control, and on what grounds?

Its answer is that manageability is a property of the **contour** around the system — the externally specified set of admissible trajectories, independent supervision, and the ability to stop — rather than a property of the trained model. The theory separates four conditions that are checked independently:

- **C** — externally specified contour and complete mediation;
- **I** — invariance (the contour holds under the system's actions);
- **O** — independent observability, including owner-attested independence of observation from the agent (K2) and journal completeness;
- **T** — finite revocability: the safe stop time is measured and bounded by a class-specific limit.

The admission gate is `G = C · I · O · T`; the index `U = A · G` combines the gate with the share of decisions made without an operator (`A`). `U` is an index of retained managed autonomy, not a probability of safety.

The manuscript states its limits explicitly: the theory does **not** formally prove semantic alignment of open neural networks in the general case, does **not** guarantee prevention of global catastrophic risks, and its numerical example comes from a single illustrative contour (N = 1). Some thresholds are conventions and are marked as such.

## Read

- Landing page: <https://codemus.ru/theory>
- Full manuscript (HTML): <https://codemus.ru/theory/manuscript>
- PDF, edition 1.7: <https://codemus.ru/downloads/codemus-theory-1.7.pdf>

The manuscript includes an English abstract (`Abstract`) alongside the Russian text.

## Contents of the revision

The consolidated manuscript has 20 sections, including:

1. Problem statement and scope
2. Object, subject, and boundaries
3. Core of the theory: four conditions
4. Formal model
5. Corollaries and theorems (T-INV, T-SELF, T-OTZ) and a summary of the mathematical core
6. Difference from related approaches and novelty
7. Predictions and refutability
8. Empirical verification programme
9. Applicability and limitations
10. Related work, threats to validity, reproducibility
11. Conflict of interest, citation, claims, conclusion

## How to cite

```bibtex
@misc{lebedykov2026theory,
  author       = {Лебедьков, К. В. and Лебедькова, Е. Д. and Лебедьков, Р. К.},
  title        = {Теория управляемой автономии ИИ: контур, надзор и критерий управляемости},
  year         = {2026},
  month        = dec,
  howpublished = {Кодемус. Рабочая редакция 1.7},
  url          = {https://codemus.ru/theory},
  doi          = {10.5281/zenodo.25730154},
  note         = {PDF: https://codemus.ru/downloads/codemus-theory-1.7.pdf}
}
```

A `CITATION.cff` file is included in this repository for GitHub's citation widget.

## Status

This is a working paper (edition 1.7), not a peer-reviewed publication and not a certification of any system. The authors welcome technical criticism, counterexamples, and replication attempts.

Preprint: Zenodo, DOI [10.5281/zenodo.25730154](https://doi.org/10.5281/zenodo.25730154) (this version); concept DOI [10.5281/zenodo.25730153](https://doi.org/10.5281/zenodo.25730153).

## Contact

Engineering studio Codemus (Кодемус), Orenburg, Russia — <https://codemus.ru> · hello@codemus.ru
