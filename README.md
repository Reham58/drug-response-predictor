# drug-response-predictor

Lapatinib inhibits EGFR and HER2. Sort 42 cancer types by how sensitive their cell lines are to it and the three most sensitive are head and neck, oral cavity and oesophageal carcinomas - the third labelled squamous, the other two sharing that epithelial territory without GDSC saying so - with breast carcinoma eighth - both arms of a dual inhibitor recovered from expression-linked sensitivity data with nothing in the analysis told what the drug does. That was a prediction made before the figure was drawn, and it is the reason this project is worth running: the answers can be checked.

Two questions, in order. Does basal gene expression predict how sensitive a cancer cell line is to a given drug, and if it does, do the genes the model leans on include the drug's known target. The second is the interesting one - a model that predicts sensitivity without recovering the mechanism is a black box, where a model that independently finds EGFR important for an EGFR inhibitor has found something checkable.

The model comparison and both baselines are complete. The SHAP target-recovery analysis is not.

## Data

Genomics of Drug Sensitivity in Cancer (GDSC2), from the Sanger Cell Model Passports: https://cellmodelpassports.sanger.ac.uk/downloads

- Fitted dose-response: `GDSC2_fitted_dose_response_27Oct23.xlsx`, 21.1 MB, downloaded 27 December 2026. One LN_IC50 per cell line per drug, where LN_IC50 is the natural log of the half-maximal inhibitory concentration and lower means more sensitive.
- Basal expression: `rnaseq_merged_20260323.zip`, 1.20 GB, RSEM TPM from Cell Model Passports. The older GDSC distribution used RMA-normalised microarray data and the current portal serves RNA-seq, so the normalisation differs from what older papers describing this dataset assume.
- Model annotation: `model_list_20260921.csv`, 932 KB, carrying tissue, cancer type and the cross-references between identifier systems.

GDSC used to be distributed from cancerrxgene.org, which now returns HTTP 410. It is part of the Sanger DepMap and reached through the Cell Model Passports Drug Sensitivity Data and Expression Data files.

**This release carries no `COSMIC_ID` column.** Cell lines are keyed by `SANGER_MODEL_ID`, and the RNA-seq matrix uses the same identifier for its columns, so the two tables join on it directly with no cross-reference needed. Older descriptions of this dataset assume a COSMIC join; that route still exists through the model annotation file and is unnecessary here.

Focus drugs are lapatinib (EGFR/HER2) and erlotinib (EGFR), chosen because their targets are known in advance - which makes question 2 a test with a right answer rather than an exploration.

## What is in the dose-response table

Measured 27 December 2026, before any modelling.

| | |
| --- | --- |
| Rows | 242,036 |
| Columns | 16 |
| Drugs | 286 |
| Cell lines | 969 |

Coverage for the candidate drugs, all EGFR-family inhibitors:

| Drug | Cell lines tested |
| --- | --- |
| Lapatinib | 966 |
| Afatinib | 966 |
| Gefitinib | 958 |
| Erlotinib | 955 |

Sample size is not what limits this project. Each candidate was screened against essentially the whole panel, 955 to 966 of 969, so what survives into modelling is set by the overlap with expression data rather than by the screen. I state these before any result is known so that every later claim can be read against the n it was computed on.

## After the join

The RNA-seq matrix is 41,145 genes across 1,898 cell lines in wide format. One gene symbol appears twice and the first occurrence is kept, leaving 41,144. Joined to the dose-response table on `SANGER_MODEL_ID` with an inner join:

| Drug | Screened | With expression |
| --- | --- | --- |
| Lapatinib | 966 | **941** |
| Afatinib | 966 | 941 |
| Gefitinib | 958 | 933 |
| Erlotinib | 955 | 930 |

941 cell lines have both expression and a lapatinib response. Of the 1,898 with expression, 957 were never screened against lapatinib and drop out; only 25 of the 966 screened lack expression data.

**Rebuilt from scratch on 28 December, and the data pipeline held exactly.** Both source files were re-downloaded to an empty runtime and `notebooks/drug_response_predictor.ipynb` was run end to end: the duplicate gene symbol, 1,898 expression rows, 966 screened lines, the 941-line join and the 2,000-gene selection all came back identical, and so did the variance ranks of all four genes the target-recovery question depends on - EGFR 244, ERBB3 312, ERBB2 1,243, KRT5 58. Those ranks are the sharpest check available, because each one depends on every upstream step being identical.

The models did not all land identically, and the table below reports the committed notebook rather than the earlier session. Random forest moved from RMSE 1.363 / r 0.505 to 1.366 / 0.499 and the MLP's correlation from 0.416 to 0.425; Elastic Net, gradient boosting and both baselines reproduced to three decimals. The differences are smaller than the spread between the three leading models, so nothing in the conclusion moves - but the figures quoted here are the ones the committed code produces, not the ones I happened to see first.

### Batch structure

The expression data does not come from one laboratory. Each cell line's RNA-seq comes from either the Broad or the Sanger, recorded in the `data_source` header row:

| | Broad | Sanger |
| --- | --- | --- |
| All cell lines | 1,203 | 695 |
| In the lapatinib join | 544 | 397 |

**The join is not centre-neutral.** Broad supplies 63.4% of all cell lines but 57.8% of the joined set, a 5.6-point shift, and on a 2x2 of joined against not-joined by centre that is Fisher p = 7e-07, odds ratio 0.62 - Sanger lines are over-represented among those that survive. The shift is small in absolute terms and I have not corrected for it, but it is a real selection rather than the neutral one I first took it for. Both centres remain a potential batch effect, because different library preparation and sequencing between centres produces systematic differences unrelated to biology - which is checked explicitly below rather than assumed away.

### Response distribution

LN_IC50 for lapatinib across the 941 joined lines:

| | |
| --- | --- |
| Mean | 3.196 |
| Median | 3.024 |
| Std | 1.572 |
| Min | -2.639 |
| Max | 7.850 |

The scale is the natural log of IC50 in micromolar, so the observed range spans between four and five orders of magnitude in potency - 10.5 natural-log units, 4.6 powers of ten. The distribution is close to symmetric with a mild right skew, and the sensitive lines this question is really about sit in the left tail and are the minority, which means an error metric averaged over all 941 is dominated by the resistant bulk. I read the reported metrics with that in mind.

### Sensitivity by cancer type

`figures/ic50_by_tissue.png`. Median LN_IC50 per cancer type across the 941 lines, 42 types, sorted by median.

The five most sensitive types, with breast carcinoma added for comparison (ranks 6 and 7 omitted):

| Cancer type | Median LN_IC50 | n |
| --- | --- | --- |
| Head and Neck Carcinoma | 1.14 | 17 |
| Oral Cavity Carcinoma | 1.60 | 23 |
| Esophageal Squamous Cell Carcinoma | 1.78 | 26 |
| T-Lymphoblastic Leukemia | 1.85 | 17 |
| Esophageal Carcinoma | 1.88 | 9 |
| **Breast Carcinoma** | **2.26** | **50** |

Breast carcinoma ranks 8th of 42. The least sensitive are mesothelioma at 4.60, pancreatic carcinoma at 4.40 and bladder carcinoma at 4.34, so the spread between most and least sensitive median is 3.46 log units, roughly a 32-fold difference in median IC50. That figure is anchored on mesothelioma at n = 7, which is exactly the group size the caveat below disowns: taking pancreatic carcinoma at n = 30 as the resistant end instead gives 3.26 log units and 26-fold, which is the number I would defend.

Breast carcinoma also has a wide interquartile range with a long lower tail, which is what a mixed population looks like: HER2 amplification is a minority of breast cancers, so a uniformly sensitive breast group would have been the surprising result.

**Two caveats rather than none.** Several of these medians rest on small groups - biliary tract n = 4, T-cell non-Hodgkin's lymphoma n = 7, mesothelioma n = 7 - and a median over four cell lines carries little weight, which is why n sits beside every figure. And two lymphoid types appear high in the sensitive list, which the EGFR/HER2 account does not explain; that may be general cytotoxicity at the concentrations screened rather than on-target activity, and I record it as an open observation instead of fitting it into the story.

## Feature selection

The 2,000 most variable genes across the 941 lines, of 41,144. A gene expressed at the same level everywhere cannot explain differences in anything, and 41,144 features against 941 samples is far more unknowns than equations.

Whether the drug's own targets survive the cut was checked before any model was fitted, because question 2 depends on them:

| Gene | Variance rank | In top 2,000 |
| --- | --- | --- |
| KRT5 | 58 | yes |
| EGFR | 244 | yes |
| ERBB3 | 312 | yes |
| ERBB2 | 1,243 | yes |
| TP53 | 4,282 | **no** |

**ERBB2 survives at rank 1,243.** HER2 is one of lapatinib's two targets and it sits in the bottom half of the selected set, so a threshold of 1,000 genes rather than 2,000 would have removed it before modelling with no error raised, and the HER2 half of the target-recovery question would have become unanswerable by construction. The threshold is a choice the result depends on, not a detail.

**TP53 is excluded, and that is the method working rather than failing.** TP53 acts largely through mutation rather than through expression level, so its transcript varies less than its function does between cell lines. That is not the same as not at all: nonsense and frameshift alleles trigger nonsense-mediated decay and do lower the transcript. But point mutations, which are most of TP53's spectrum, leave expression close to untouched while abolishing the protein's activity. Variance ranking selects genes that vary, which is not the same as genes that matter, and this feature set is structurally blind to genes whose importance is not transcriptional.

**KRT5 ranks 58th**, among the most variable genes in the panel. Keratin 5 is a basal and squamous marker, and the same squamous signal independently puts head and neck, oral cavity and oesophageal carcinomas at the sensitive end of the figure above.

## PCA, the batch check, and a lineage confounder

`figures/pca_batch_check.png`. PCA on the 2,000 selected genes, standardised, 50 components retained covering 68.8% of total variance.

### The batch effect is detectable and minor

Point-biserial correlation between each leading component and the sequencing centre:

| Component | Variance explained | r with centre | p |
| --- | --- | --- | --- |
| PC1 | 18.4% | +0.050 | 0.12 |
| PC2 | 10.9% | +0.084 | 0.0098 |
| PC3 | 7.9% | -0.045 | 0.17 |
| PC4 | 2.9% | +0.223 | 4.4e-12 |
| PC5 | 2.2% | -0.186 | 8.6e-09 |

The three components carrying the most variance show no meaningful association with sequencing centre and two are not significant at all. Where the centre is detectable, PC4 and PC5, those components carry 5.1% of the variance between them, and Broad and Sanger samples are visibly intermixed through the PC1/PC2 plane.

I report effect sizes beside the p-values deliberately. At n = 941, PC2's p of 0.0098 corresponds to a correlation of 0.084, meaning the sequencing centre accounts for 0.7% of that component. Significance at this sample size separates an effect from zero rather than establishing that it matters.

**No batch correction applied.** The data is analysed as it stands and this check is the justification.

### PC1 separates haematological from solid tumours

The leading component, at 18.4% of variance, splits the panel into two clearly separated groups. The smaller has 164 cell lines and its ten most common cancer types are all haematological: B-cell non-Hodgkin's lymphoma (36), acute myeloid leukaemia (29), B-lymphoblastic leukaemia (20), T-lymphoblastic leukaemia (17), plasma cell myeloma (15), Burkitt's lymphoma (13) and others.

Median lapatinib LN_IC50 is **2.53 in the haematological group against 3.24 in the rest** - 0.71 log units, about 0.45 of a standard deviation, with blood cancer lines the more sensitive.

**This is the confounder that most affects how any result here should be read.** The dominant axis of expression variation separates blood from solid tumours, and that same split carries real information about lapatinib sensitivity, so a model could predict sensitivity well by detecting lineage without using anything about EGFR or HER2 biology.

Haematological lines are not expected to depend on EGFR or HER2 signalling, so this is unlikely to be on-target activity. It also explains the observation recorded earlier before its cause was known: two lymphoid types appeared high in the sensitivity ranking and the EGFR/HER2 account could not accommodate them.

So the model comparison includes a **lineage-only baseline** - a predictor using nothing but whether a line is haematological or solid. Any expression model that does not clearly beat it has learned lineage rather than pharmacology, and the mean baseline alone would never have revealed that.

## Model comparison

5-fold cross-validation (`KFold(5, shuffle=True, random_state=0)`), out-of-fold predictions via `cross_val_predict`, on the 2,000 most variable genes.

| Model | RMSE | Pearson r | p | Non-converged fits |
| --- | --- | --- | --- | --- |
| **Random forest** | **1.366** | **0.499** | 1.6e-60 | 0 |
| Elastic Net | 1.371 | 0.489 | 1.3e-57 | 0 |
| Gradient boosting | 1.386 | 0.471 | 4.9e-53 | 0 |
| MLP | 1.504 | 0.425 | 1.2e-42 | 0 |
| Lineage only | 1.556 | 0.137 | 2.5e-05 | 0 |
| Mean baseline | 1.572 | -0.063 | 5.2e-02 | 0 |

Lineage here is the cancer-type label, haematological against solid, covering 161 of the 941 lines - close to but not the same as the 164-line PC1 cluster above, which is why this figure differs slightly from a PC1-based split.

**Expression predicts lapatinib sensitivity, and it is not predicting lineage.** The best model cuts RMSE 13.1% against the mean baseline and 12.2% against lineage only, with a correlation of 0.499 between observed and out-of-fold predicted LN_IC50 - close to a quarter of the variance accounted for, r-squared 24.9%.

**Three unrelated model families land in the same place, and that is the result.** Random forest 1.366, Elastic Net 1.371, gradient boosting 1.386 - a spread of 0.020 RMSE, 1.5%, with correlations from 0.471 to 0.499. A regularised linear model, a bagged tree ensemble and a boosted tree ensemble make quite different assumptions about how predictors combine, and at n = 941 nothing separates them.

The reading is that the ceiling is in the data rather than in the choice of algorithm. Naming any one of the three as best would be reporting noise: the spread across all three is 0.020 RMSE, about a tenth of the 0.206 that separates the best of them from the mean baseline.

**The MLP is the only learned model that sits apart**, 10.1% worse on RMSE than the random forest while still beating the mean by 4.3%. With 2,000 features against 941 samples and no architecture search, a network has far more parameters than the data constrains; this is the expected outcome rather than a surprising one, and I report it instead of dropping it, because a negative result from the most fashionable method is the one most worth stating.

`figures/mlp_loss.png` is the evidence rather than the assertion. Training loss falls from 4.9 to **0.0022** - the network has effectively memorised 941 samples - while validation R² peaks at **0.1012** inside the first ten epochs and then flattens and drifts slightly down for twenty more. That is overfitting in its plainest form: the model keeps learning the training set long after it has stopped learning anything that generalises. Early stopping fired at epoch 31 of a permitted 2,000, so the best weights came from the peak at epoch 9 and nothing after it improved on that.

The hold-out R² of 0.1012 puts the correlation at **0.32 or better** - √R² is a lower bound on |r|, not an equivalent, since R² also penalises miscalibration - against the random forest's 0.499. It is not the same quantity as the table above and should not be read against it - this is one 15% validation split carved from a single fit, where the table reports out-of-fold predictions across five folds - but both say the same thing about where this model sits.

Gradient boosting was run with `max_features="sqrt"`, considering about 45 features at each split rather than all 2,000. That is a change from the planned defaults and a real change to the model and not only a speed setting, since it adds randomness per split as random forests do by default. It brought the fit to 14 seconds.

**The lineage confounder turned out weak.** Knowing only whether a line is haematological or solid gives r = 0.137 and an RMSE 1.0% better than predicting the mean, 1.9% of the variance. The lineage split is real and visible in the leading principal component but carries little of the predictive signal, so the expression models are doing something substantially more than detecting tissue of origin - a conclusion only available because the baseline was built and measured rather than assumed in either direction.

**The mean baseline's correlation is the scale for reading the others.** A constant prediction should correlate with nothing, and r = -0.063 is noise - but at n = 941 that noise reaches p = 0.052. Alongside the PCA result above it is a second reminder in the same analysis that at this sample size a p-value near 0.05 establishes almost nothing on its own.

### Convergence

The first attempt used the planned `max_iter=5000` and produced `ConvergenceWarning: Objective did not converge` on every inner fit, with duality gaps of 0.14 to 0.49 against tolerances of 0.115 to 0.129 - close, but not converged. The figures above come from a re-run with `max_iter=50000`, `eps=1e-2` and `selection="random"`, which converged cleanly on every fit.

`tol` was left at its default deliberately. Raising it to 1e-3 would have pushed the tolerance above every observed duality gap and silenced the warnings without improving a single fit. Restricting the alpha path with `eps=1e-2` is a different matter, because it removes the near-unregularised fits that both fail to converge and would never be selected by cross-validation at 2,000 features against 941 samples.

The non-converged count sits in the table so that a clean run is visible as clean rather than assumed.

## Status

- [x] Repository and plan
- [x] Dose-response data downloaded and characterised
- [x] Expression data joined; 941 cell lines for lapatinib
- [x] Sensitivity by cancer type
- [x] PCA and the Broad/Sanger batch check; lineage confounder identified
- [x] Feature selection: 2,000 most variable genes; both targets retained
- [x] Elastic Net, random forest, gradient boosting, MLP, and both baselines
- [ ] SHAP and target recovery
- [ ] v1.0

Results are reported whichever way they come out, including if no model beats the baseline. Several GDSC drugs are not predictable from basal expression alone, and a negative result with its sample size stated is the useful finding in that case.

## How to run it

```bash
conda env create -f environment.yml
conda activate drug-response
jupyter lab notebooks/drug_response_predictor.ipynb
```

`notebooks/drug_response_predictor.ipynb` is self-contained: it downloads both source files itself, so it runs from nothing in a fresh Colab runtime, which is where the committed outputs came from. Every figure and every number in this README is produced by it, with one exception - the SHAP analysis is not written yet, and the target-recovery question it answers is still open.

**Versions.** Every figure above was produced on Python 3.13.18, pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1 and scipy 1.16.3. `environment.yml` pins those rather than taking the latest, because unpinned it resolved to pandas 3.1.2 - a major release where Copy-on-Write and the dedicated string dtype became the default - and to scikit-learn 1.9.1, three minor versions ahead of the one these results came from. Estimator defaults and solver details can change across that gap, so the pinned file reproduces the run instead of approximating it. I checked rather than assumed: on win-64 the pinned environment solves and every package resolves from conda-forge. That checks the file, not the platform - these figures were produced in Colab, so the linux-64 build is the one they actually came from and it is not the one tested here.

## License

MIT
