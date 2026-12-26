# drug-response-predictor

Predicting drug sensitivity in cancer cell lines from gene expression, and testing whether the model rediscovers the drug's known target.

## The question

Two questions, in order:

1. Does basal gene expression predict how sensitive a cancer cell line is to a given drug?
2. If it does, do the genes the model relies on include the drug's known molecular target?

The second question is the interesting one. A model that predicts sensitivity without recovering the mechanism is a black box; a model that independently identifies EGFR as important for an EGFR inhibitor has found something checkable.

## Data

Genomics of Drug Sensitivity in Cancer (GDSC2), from the Sanger Cell Model Passports: https://cellmodelpassports.sanger.ac.uk/downloads

- Fitted dose-response: one LN_IC50 per cell line per drug. LN_IC50 is the natural log of the half-maximal inhibitory concentration; lower means more sensitive.
- RMA-normalised basal expression: ~17,000 genes across cell lines.

The GDSC data was previously distributed from cancerrxgene.org, which no longer serves downloads. It is now part of the Sanger DepMap and reached through the Cell Model Passports Drug Sensitivity Data and Expression Data files.

The two tables are joined on COSMIC cell line ID. Sample sizes after the join are reported per drug in the results, because the overlap differs by the drug and it determines what can be concluded.

Focus drugs: lapatinib (EGFR/HER2) and erlotinib (EGFR), chosen because their targets are known in advance, which makes question 2 a test with a right answer rather than an exploration.

## Method

- Feature selection: the 2,000 most variable genes across cell lines.
- Scaling applied inside the cross-validation pipeline, not before it, so that no test-fold information reaches the fitted scaler.
- Models compared against a mean-prediction baseline: Elastic Net, random forest, gradient boosting, and an MLP.
- Metrics: RMSE and Pearson correlation between predicted and observed ln(IC50), from 5-fold cross-validation.
- Interpretation: SHAP values on the fitted tree model, then checking where the drug's known targets rank among the contributing genes.

## Status

- [x] Repository and plan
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
