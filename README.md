# Peptide Sequence Analysis

An exploratory bioinformatics project investigating how peptide sequence length and composition relate to physicochemical properties.

## Workflow

1. Load a peptide table using pandas.
2. Filter missing and invalid sequences, restrict length and select monomers.
3. Compute molecular weight, aromaticity, instability index, isoelectric point and GRAVY (hydrophobicity) with Biopython.
4. Explore feature distributions, correlations and differences across categories using Seaborn and Matplotlib.

The original exploratory analysis produced a cleaned table of 17,792 peptide sequences with computed descriptors. The original dataset and its saved notebook results are intentionally not included because redistribution rights have not been established.

## Run the notebook

```bash
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
jupyter notebook
```

Open notebooks/peptide_analysis.ipynb. It runs the same exploration on a small, deliberately synthetic dataset (data/synthetic_peptides.csv) with dummy categories and a few invalid rows for checking the filtering logic. These artificial sequences are only a software example and are not biological findings.

![Sequence length distribution on synthetic sample](results/synthetic_quality_control.png)

The sample passes the basic data quality check: 96 of 99 artificial rows meet the specified sequence, length and complexity filters.

To reproduce the original analysis, replace the data path with a dataset you are authorized to use. It must include the SEQUENCE, COMPLEXITY, SYNTHESIS TYPE and TARGET GROUP columns.

## Limitations

This is exploratory data analysis, not a predictor of biological activity. No clinical or experimental conclusions are inferred from the synthetic demo.
