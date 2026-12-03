# EU-OS Bioactives data upload

Notebooks that turn the EU-OPENSCREEN Bioactives Cell Painting profiles into the format of the European Chemical Biology Database (ECBD), and that build the REMBI metadata for the BioImage Archive (BIA) submission.

The Bioactives dataset (Wolff et al. 2025, *iScience*, [10.1016/j.isci.2025.112445](https://doi.org/10.1016/j.isci.2025.112445)) was imaged at four sites (FMP, IMTM, MEDINA, USC). The images are published in the Cell Painting Gallery as `cpg0036-EU-OS-bioactives`. Each site and cell line is processed as its own dataset.

## Data requirements

### ECBD format

For each dataset the workflow writes two files:

- `<date>_<SITE>_<CELLLINE>_consensus_ENDPOINT.csv`: one consensus profile per compound (median over replicates), with a metadata block followed by the features
- `<date>_<SITE>_<CELLLINE>_consensus_RESULT.csv`: one row per compound identifier (EOS), with the control definitions (DMSO, Nocodazole, Tetrandrine) and empty result columns for later completion

Conventions:

- Column names follow the JUMP / Cell Painting Gallery convention and keep the `Metadata_` prefix. Pipeline names are renamed once, at export (`standardise_columns`)
- Controls are harmonised to `CONTROL-DMSO`, `CONTROL-Nocodazole` and `CONTROL-Tetrandrine`
- Constant attributes (library, cell line, time point, processing steps) are written to every row, because they become ambiguous once rows from several datasets are pooled
- Controlled values for source, library, cell line and acquisition mode are checked before writing
- `Metadata_PCA_1` and `Metadata_PCA_2` are a dataset-local PCA, not comparable across datasets

Processing steps written to the ENDPOINT files:

| Step | Method |
|---|---|
| Aggregation | median per well |
| Normalisation | `mad_robustize` against DMSO, per plate |
| Batch correction | none |
| Feature selection | correlation (threshold 0.9) |
| Consensus | median over replicates |

### REMBI

The REMBI notebook builds a REMBI v1.5 document for the BIA from collector tables (methods, key resources, imaging settings, authors, affiliations, analysis) and the publication. A checker reports values that are missing or disagree between sources before the document is built.

## Repository structure

```
notebooks/
├── 01_normalization.ipynb
├── 02_feature_reduction.ipynb
├── 03_consensus_profiles.ipynb
├── 04_rembi_pipeline_prototype.ipynb
└── 05_EACL_consensus.ipynb
```

| Notebook | What it does |
|---|---|
| `01_normalization.ipynb` | Normalises each plate to its DMSO wells (pycytominer, `mad_robustize`) |
| `02_feature_reduction.ipynb` | Derives a reduced feature set per dataset (variance, outlier and correlation filter) and applies it to every plate |
| `03_consensus_profiles.ipynb` | Merges the compound annotations, builds consensus profiles, adds the PCA and writes the ENDPOINT and RESULT files |
| `04_rembi_pipeline_prototype.ipynb` | Builds and checks the REMBI v1.5 metadata for the BIA submission |
| `05_EACL_consensus.ipynb` | ENDPOINT and RESULT files for the EACL plates imaged at IMTM |

## Running

Run the notebooks in order. Input and output locations come from `bioactives_data_upload.paths` (`data_root`, `output_root`); adjust them there for your machine. Shared functions (feature vector, feature reduction) are in `eu_os_utils`.

## Requirements

Python 3 with pandas, pycytominer, scikit-learn, openpyxl and Jupyter.

The notebooks also use `eu_os_utils`, an internal EU-OPENSCREEN package that is not public yet. It provides the feature vector selection and the feature reduction used in notebooks 01–03 and 05.

## License

Code: BSD 3-Clause License, see [LICENSE](LICENSE). The data is published under CC BY 4.0.

## Use of AI

Parts of this workflow were generated and improved with Claude (Anthropic). The requirements were defined and drafted by hand in discussion with the ECBD team. The results were checked manually for correctness and consistency with the requirements.