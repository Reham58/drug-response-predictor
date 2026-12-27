# drug-response-predictor

Predicting drug sensitivity in cancer cell lines from gene expression, and testing whether the model rediscovers the drug's known target.

## The question

Two questions, in order:

1. Does basal gene expression predict how sensitive a cancer cell line is to a given drug?
2. If it does, do the genes the model relies on include the drug's known molecular target?

The second question is the interesting one. A model that predicts sensitivity without recovering the mechanism is a black box; a model that independently identifies EGFR as important for an EGFR inhibitor has found something checkable.

## Data

Genomics of Drug Sensitivity in Cancer (GDSC2), from the Sanger Cell Model Passports: https://cellmodelpassports.sanger.ac.uk/downloads

- Fitted dose-response: `GDSC2_fitted_dose_response_27Oct23.xlsx` (21.1 MB), downloaded 27 December 2026. One LN_IC50 per cell line per drug; LN_IC50 is the natural log of the half-maximal inhibitory concentration, and lower means more sensitive.
- Basal expression: RNA-seq from Cell Model Passports. The older GDSC distribution used RMA-normalised microarray data; the current portal serves RNA-seq instead, so the normalisation differs from what older papers using this dataset describe.
- Model annotation: `model_list_20260921.csv` (932 KB), the cell line table carrying tissue, cancer type and the cross-references between identifier systems.

The GDSC data was previously distributed from cancerrxgene.org, which no longer serves downloads. It is now part of the Sanger DepMap and reached through the Cell Model Passports Drug Sensitivity Data and Expression Data files.

**Identifiers.** This GDSC2 release carries no `COSMIC_ID` column; cell lines are keyed by `SANGER_MODEL_ID`, with `CELL_LINE_NAME` alongside it. Older descriptions of this dataset, including earlier drafts of this README, assume a COSMIC join. The model annotation table cross-references both, so either route is available; the one actually used is recorded here once the join has been run and its surviving sample size measured.

Sample sizes after the join are reported per drug in the results, because the overlap differs by drug and determines what can be concluded.

Focus drugs: lapatinib (EGFR/HER2) and erlotinib (EGFR), chosen because their targets are known in advance, which makes question 2 a test with a right answer rather than an exploration.

## Method

- Feature selection: the 2,000 most variable genes across cell lines.
- Scaling applied inside the cross-validation pipeline, not before it, so that no test-fold information reaches the fitted scaler.
- Models compared against a mean-prediction baseline: Elastic Net, random forest, gradient boosting, and an MLP.
- Metrics: RMSE and Pearson correlation between predicted and observed ln(IC50), from 5-fold cross-validation.
- Interpretation: SHAP values on the fitted tree model, then checking where the drug's known targets rank among the contributing genes.

## What is in the dose-response table

Measured 27 December 2026, before any modelling.

| | |
| --- | --- |
| Rows | 242,036 |
| Columns | 16 |
| Drugs | 286 |
| Cell lines | 969 |

Coverage for the candidate focus drugs, all EGFR-family inhibitors:

| Drug | Cell lines tested |
| --- | --- |
| Lapatinib | 966 |
| Afatinib | 966 |
| Gefitinib | 958 |
| Erlotinib | 955 |

**Sample size is not a constraint on this project.** Each candidate drug was screened against essentially the whole panel - 955 to 966 of 969 cell lines - so the number that survives into modelling is set by the overlap with the expression data, not by the drug screen. These figures are stated before any result is known, so that every later claim can be read against the n it was computed on.

The table also carries `CANCER_TYPE` and `PUTATIVE_TARGET` directly, which supplies the tissue labels for the stratified figures and the known-target list that question 2 is checked against.

## Status

- [x] Repository and plan
- [x] Dose-response data downloaded and characterised
- [ ] Join and exploratory figures
- [ ] Model comparison table
- [ ] SHAP and target recovery
- [ ] v1.0

Results will be reported whichever way they come out, including if no model beats the baseline. Several GDSC drugs are not predictable from basal expression alone, and a negative result with its sample size stated is the useful finding in that case.

## How to run it

```bash
conda env create -f environment.yml
conda activate drug-response
jupyter lab notebooks/
```

## License

MIT
