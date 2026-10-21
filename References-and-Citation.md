# References and How to Cite This Repository

## 1. Cite the repository itself

For results produced with these `.m` files, cite **the software** in addition to any background theory papers. This recognizes the implementation used in the research. The main source repository contains `CITATION.cff`; after its author/URL placeholders are filled in, GitHub can present a **Cite this repository** option.

Recommended citation elements:

- Software author/maintainer name(s).
- Repository title: **FTN-RRC-Turbo-Equalization**.
- Version, release tag, and/or the exact Git commit used for results.
- Persistent DOI if an archival release has been deposited (e.g., with Zenodo), otherwise a stable repository URL.
- Access date if required by the target journal's citation style.

**Do not invent a DOI**. Add a DOI here only after an actual public archival release has been minted. GitHub Wiki pages themselves live in a **separate Git repository** from the main `.m` files, so a scientific source citation should generally point to the code release, not only the Wiki.

## 2. Fundamental research references

These foundational publications give readers paths to the main ideas; they are **not claimed to be the origin of this project's exact code**.

1. **FTN signaling.** J. E. Mazo, “Faster-Than-Nyquist Signaling,” *Bell System Technical Journal*, vol. 54, pp. 1451–1462, 1975. DOI: [10.1002/j.1538-7305.1975.tb02043.x](https://doi.org/10.1002/j.1538-7305.1975.tb02043.x).
2. **BCJR algorithm.** L. R. Bahl, J. Cocke, F. Jelinek, and J. Raviv, “Optimal Decoding of Linear Codes for Minimizing Symbol Error Rate,” *IEEE Transactions on Information Theory*, vol. 20, no. 2, pp. 284–287, 1974. DOI: [10.1109/TIT.1974.1055186](https://doi.org/10.1109/TIT.1974.1055186).
3. **Whitened matched filter / ISI detection.** G. D. Forney Jr., “Maximum-Likelihood Sequence Estimation of Digital Sequences in the Presence of Intersymbol Interference,” *IEEE Transactions on Information Theory*, vol. 18, no. 3, pp. 363–378, 1972. DOI: [10.1109/TIT.1972.1054829](https://doi.org/10.1109/TIT.1972.1054829).
4. **Turbo equalization.** C. Douillard, M. Jézéquel, C. Berrou, A. Picart, P. Didier, and A. Glavieux, “Iterative Correction of Intersymbol Interference: Turbo-Equalization,” *European Transactions on Telecommunications*, vol. 6, no. 5, pp. 507–511, 1995. DOI: [10.1002/ett.4460060506](https://doi.org/10.1002/ett.4460060506).

## 3. Useful MATLAB references

- [MathWorks `rcosdesign`](https://www.mathworks.com/help/signal/ref/rcosdesign.html) — root-raised-cosine pulse design (availability/help paths depend on release).
- [MathWorks `poly2trellis`](https://www.mathworks.com/help/comm/ref/poly2trellis.html) — generator-polynomial/trellis convention.
- [MathWorks Communications Toolbox](https://www.mathworks.com/products/communications.html) — toolbox functions needed to run the scripts.

## 4. Repository citation snippet (template, not yet a complete citation)

```text
AUTHOR(S). FTN-RRC-Turbo-Equalization [Computer software].
Version / release or Git commit, YEAR.
Repository: https://github.com/YOUR-USERNAME/FTN-RRC-Turbo-Equalization
DOI: [include only if actually assigned]
```

Please replace `AUTHOR(S)`, `YOUR-USERNAME`, version, and year before using this in a publication. When describing method details, distinguish the literature's general framework from the **specific reduced-memory, equivalent-channel choices of this repository**.

**Next:** [Home](Home) · [Assumptions and Limitations](Assumptions-and-Limitations)
