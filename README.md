# Carbon isotopes in Hawaiian melt inclusions

This repository contains the code and data for *Hawaiian melt inclusions do not resolve a core carbon isotope signature*, a Letter by J. Shea, J. Maclennan and O. Shorttle in reply to Moussallam et al. (2026).

The notebook compares Hawaiian melt inclusions with undegassed melts from Siqueiros and Borgarhraun (Fig. 1) and tests how the inferred parental melt δ¹³C depends on the assumed initial CO₂ concentration (Fig. 2).

## Reproducing the analysis

Tested with Python 3.12 and the versions in [`requirements.txt`](requirements.txt). Run these commands from the repository root.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab code/reply_analysis.ipynb
```

Run all cells in [`reply_analysis.ipynb`](code/reply_analysis.ipynb) in order. The notebook reads the three CSV files in [`data/`](data/), checks the sample counts and fitted values against the Letter, writes the three derived tables to [`results/`](results/), and saves both figures in [`figures/`](figures/) as PDF and PNG files.

## Data sources

- **Hawaiian melt inclusions.** Moussallam et al. (2026). [Isotopically heavy carbon in the core](https://doi.org/10.1073/pnas.2610912123). *Proc. Natl. Acad. Sci. U.S.A.* **123**, e2610912123. Table S1 and values reported in the text.
- **Siqueiros and Borgarhraun melts.** Shea et al. (2026). [A revised carbon isotope composition of the convecting upper mantle](https://doi.org/10.7185/geochemlet.2610). *Geochem. Persp. Lett.* **39**, 36–41. Supplementary data and Table S-4.

## Citation and licence

Please cite the Letter and the version of the code and data you used. See [`CITATION.cff`](CITATION.cff) for citation details. For an archived release, use its version-specific Zenodo DOI. For an unarchived commit, link to the commit on GitHub.

The code and derived outputs are released under the [MIT licence](LICENSE). Published source data remain subject to their original terms.

## Contact

Joshua Shea · Department of Earth Sciences, University of Cambridge · [jjs83@cam.ac.uk](mailto:jjs83@cam.ac.uk)
