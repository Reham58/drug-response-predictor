# drug-response-predictor

Predicting drug sensitivity in cancer cell lines from gene expression, and testing whether the model rediscovers the drug's known target. All five models and both baselines are complete; the SHAP target-recovery analysis is not.

## The question

Two questions, in order:

1. Does basal gene expression predict how sensitive a cancer cell line is to a given drug?
2. If it does, do the genes the model relies on include the drug's known molecular target?

The second question is the interesting one. A model that predicts sensitivity without recovering the mechanism is a black box; a model that independently identifies EGFR as important for an EGFR inhibitor has found something checkable.

## Data

Genomics of Drug Sensitivity in Cancer (GDSC2), from the Sanger Cell Model Passports: https://cellmodelpassports.sanger.ac.uk/downloads

- Fitted dose-response: `GDSC2_fitted_dose_response_27Oct23.xlsx` (21.1 MB), downloaded 27 December 2026. One LN_IC50 per cell line per drug; LN_IC50 is the natural log of the half-maximal inhibitory concentration, and lower means more sensitive.
- Basal expression: `rnaseq_merged_20260323.zip` (1.20 GB), RNA-seq from Cell Model Passports, RSEM TPM. The older GDSC distribution used RMA-normalised microarray data; the current portal serves RNA-seq instead, so the normalisation differs from what older papers using this dataset describe.
- Model annotation: `model_list_20260921.csv` (932 KB), the cell line table carrying tissue, cancer type and the cross-references between identifier systems.

The GDSC data was previously distributed from cancerrxgene.org, which no longer serves downloads. It is now part of the Sanger DepMap and reached through the Cell Model Passports Drug Sensitivity Data and Expression Data files.

**Identifiers.** This GDSC2 release carries no `COSMIC_ID` column. Cell lines are keyed by `SANGER_MODEL_ID` (SIDM...), and the RNA-seq matrix uses the same identifier for its columns, so the two tables join directly on it with no cross-reference table needed. Older descriptions of this dataset assume a COSMIC join; that route still exists through the model annotation file, but it is unnecessary here.

Sample sizes after the join are reported per drug below, because the overlap differs by drug and determines what can be concluded.

Focus drugs: lapatinib (EGFR/HER2) and erlotinib (EGFR), chosen because their targets are known in advance, which makes question 2 a test with a right answer rather than an exploration.

## Method

*The design in full. The Status list below records what is built.*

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

## After the join

The RNA-seq matrix is 41,145 genes across 1,898 cell lines (RSEM TPM, wide format). One gene symbol appears twice and the first occurrence is kept, leaving 41,144 unique symbols. Joined to the dose-response table on `SANGER_MODEL_ID` with an inner join:

| Drug | Screened | With expression |
| --- | --- | --- |
| Lapatinib | 966 | **941** |
| Afatinib | 966 | 941 |
| Gefitinib | 958 | 933 |
| Erlotinib | 955 | 930 |

**After joining on Sanger model ID, 941 cell lines had both expression and lapatinib response.** Of the 1,898 cell lines with expression, 957 were never screened against lapatinib and drop out; only 25 of the 966 screened cell lines lack expression data.

### Batch structure

The expression data is not from one laboratory. Each cell line's RNA-seq comes from either the Broad or the Sanger, recorded in the `data_source` header row of the matrix:

| | Broad | Sanger |
| --- | --- | --- |
| All cell lines | 1,203 | 695 |
| In the lapatinib join | 544 | 397 |

The two sources are present in similar proportion before and after the join, so the join does not select for one of them. They remain a potential batch effect: different library preparation and sequencing between centres produces systematic differences unrelated to biology. Whether the leading principal components separate `data_source` rather than tissue is checked explicitly in the exploratory analysis, and the result is reported either way.

### Response distribution

LN_IC50 for lapatinib across the 941 joined cell lines:

| | |
| --- | --- |
| Mean | 3.196 |
| Median | 3.024 |
| Std | 1.572 |
| Min | -2.639 |
| Max | 7.850 |

The scale is the natural log of IC50 in micromolar, so the observed range spans between four and five orders of magnitude in potency (10.5 natural-log units, 4.6 powers of ten). The distribution is close to symmetric with a mild right skew; the sensitive cell lines that the question is really about sit in the left tail and are the minority, which means an error metric averaged over all 941 is dominated by the resistant bulk. Reported metrics are interpreted with that in mind.

### Sensitivity by cancer type

`figures/ic50_by_tissue.png`. Median LN_IC50 per cancer type across the 941 cell lines, 42 types, sorted by median.

The five most sensitive types, with breast carcinoma added for comparison (ranks 6 and 7 omitted):

| Cancer type | Median LN_IC50 | n |
| --- | --- | --- |
| Head and Neck Carcinoma | 1.14 | 17 |
| Oral Cavity Carcinoma | 1.60 | 23 |
| Esophageal Squamous Cell Carcinoma | 1.78 | 26 |
| T-Lymphoblastic Leukemia | 1.85 | 17 |
| Esophageal Carcinoma | 1.88 | 9 |
| **Breast Carcinoma** | **2.26** | **50** |

Breast carcinoma ranks 8th of 42. Least sensitive are mesothelioma (4.60), pancreatic carcinoma (4.40) and bladder carcinoma (4.34); the spread between the most and least sensitive median is 3.46 log units, roughly a 32-fold difference in median IC50.

**This was a prediction made before the figure was drawn, and it holds.** Lapatinib inhibits both EGFR and HER2. The three most sensitive types are squamous carcinomas of the head, neck and oesophagus, which are among the most consistently EGFR-driven tumour types; breast carcinoma, the HER2 arm of the drug's mechanism, sits in the sensitive quarter. Both targets of a dual inhibitor are recovered from the ordering, from expression-linked sensitivity data alone, with nothing in the analysis told what lapatinib inhibits.

Breast carcinoma also has a wide interquartile range with a long lower tail, which is what a mixed population looks like: HER2 amplification is a minority of breast cancers, so a uniformly sensitive breast group would have been the surprising result.

**Two caveats stated rather than omitted.** Several of these medians rest on small groups - biliary tract n = 4, T-cell non-Hodgkin's lymphoma n = 7, mesothelioma n = 7 - and a median over four cell lines carries little weight; the table above gives n beside every figure for that reason. And two lymphoid types appear high in the sensitive list, which the EGFR/HER2 account does not explain. That may reflect general cytotoxicity at the concentrations screened rather than on-target activity. It is recorded here as an open observation rather than fitted into the narrative.

## Feature selection

The 2,000 most variable genes across the 941 cell lines, of 41,144 available. A gene with the same expression everywhere cannot explain differences in anything, and 41,144 features against 941 samples is far more unknowns than equations.

Whether the drug's own targets survive the cut was checked before any model was fitted, because the project's second question asks whether the model recovers them:

| Gene | Variance rank | In top 2,000 |
| --- | --- | --- |
| KRT5 | 58 | yes |
| EGFR | 244 | yes |
| ERBB3 | 312 | yes |
| ERBB2 | 1,243 | yes |
| TP53 | 4,282 | **no** |

**ERBB2 survives at rank 1,243.** HER2 is one of lapatinib's two targets and it sits in the bottom half of the selected set. A threshold of 1,000 genes rather than 2,000 would have removed it before modelling, with no error raised, and the HER2 half of the target-recovery question would have become unanswerable by construction. The threshold is therefore reported as a choice the result depends on, not as a detail.

**TP53 is excluded, and that is the method working as designed rather than a fault.** TP53 acts through mutation rather than through expression level, so its transcript varies little between cell lines whose p53 function differs completely. Variance ranking selects genes that vary, which is not the same as genes that matter. This feature set is structurally blind to genes whose importance is not transcriptional, and any conclusion about which genes drive sensitivity is a conclusion about variably expressed genes only.

**KRT5 ranks 58th**, among the most variable genes in the panel. Keratin 5 is a basal and squamous marker, and the same squamous signal independently places head and neck, oral cavity and oesophageal carcinomas at the sensitive end of the figure above.

## PCA, the batch check, and a lineage confounder

`figures/pca_batch_check.png`. PCA on the 2,000 selected genes, standardised, 50 components retained (68.8% of total variance).

### The batch effect is detectable but minor

Point-biserial correlation between each leading component and the sequencing centre:

| Component | Variance explained | r with centre | p |
| --- | --- | --- | --- |
| PC1 | 18.4% | +0.050 | 0.12 |
| PC2 | 10.9% | +0.084 | 0.0098 |
| PC3 | 7.9% | -0.045 | 0.17 |
| PC4 | 2.9% | +0.223 | 4.4e-12 |
| PC5 | 2.2% | -0.186 | 8.6e-09 |

The three components carrying the most variance show no meaningful association with sequencing centre, and two of them are not significant at all. Where the centre is detectable - PC4 and PC5 - those components carry 5.1% of the variance between them. Broad and Sanger samples are visibly intermixed throughout the PC1/PC2 plane.

Effect sizes are reported beside the p-values deliberately. At n = 941, PC2's p of 0.0098 corresponds to a correlation of 0.084, meaning the sequencing centre accounts for 0.7% of that component. Significance at this sample size distinguishes an effect from zero; it does not establish that the effect matters.

**Conclusion: no batch correction applied.** The data is analysed as it stands, and this check is the justification.

### PC1 separates haematological from solid tumours

The leading component, at 18.4% of variance, splits the panel into two clearly separated groups. The smaller group has 164 cell lines, and the ten most common cancer types in it are all haematological: B-cell non-Hodgkin's lymphoma (36), acute myeloid leukaemia (29), B-lymphoblastic leukaemia (20), T-lymphoblastic leukaemia (17), plasma cell myeloma (15), Burkitt's lymphoma (13), and others.

Median lapatinib LN_IC50 is **2.53 in the haematological group against 3.24 in the rest** - a difference of 0.71 log units, about 0.45 of a standard deviation, with blood cancer lines the more sensitive.

**This is a confounder, and it is the one that most affects how any model result here should be read.** The dominant axis of expression variation separates blood from solid tumours, and that same split carries real information about lapatinib sensitivity. A model can therefore predict sensitivity well by detecting lineage, without using anything about EGFR or HER2 biology.

Haematological lines are not expected to depend on EGFR or HER2 signalling, so this is unlikely to be on-target activity. It also explains an observation recorded earlier, before the cause was known: two lymphoid cancer types appeared high in the sensitivity ranking, which the EGFR/HER2 account could not accommodate.

**The model comparison therefore includes a lineage-only baseline** - a predictor using nothing but whether a cell line is haematological or solid. Any expression model that does not clearly beat it has learned lineage rather than pharmacology, and the mean baseline alone would not have revealed that.

## Model comparison

5-fold cross-validation (`KFold(5, shuffle=True, random_state=0)`), out-of-fold predictions via `cross_val_predict`, on the 2,000 most variable genes.

| Model | RMSE | Pearson r | p | Non-converged fits |
| --- | --- | --- | --- | --- |
| **Random forest** | **1.363** | **0.505** | 5.9e-62 | 0 |
| Elastic Net | 1.371 | 0.489 | 1.3e-57 | 0 |
| Gradient boosting | 1.386 | 0.471 | 4.9e-53 | 0 |
| MLP | 1.504 | 0.416 | 1.2e-40 | 0 |
| Lineage only | 1.556 | 0.137 | 2.5e-05 | 0 |
| Mean baseline | 1.572 | -0.063 | 5.2e-02 | 0 |

Lineage here is the cancer-type label, haematological against solid, covering 161 of the 941 cell lines - close to but not identical with the 164-line PC1 cluster described above, which is why this figure differs slightly from a PC1-based split.

**Expression predicts lapatinib sensitivity, and it is not predicting lineage.** The best model reduces RMSE 13.3% against the mean baseline and 12.4% against the lineage-only baseline, with a correlation of 0.505 between observed and out-of-fold predicted LN_IC50 - roughly a quarter of the variance in sensitivity accounted for (r-squared 25.5%).

**Three unrelated model families land in the same place, and that is the result.** Random forest 1.363, Elastic Net 1.371, gradient boosting 1.386 - a spread of 0.023 RMSE, 1.7%, with correlations from 0.471 to 0.505. A regularised linear model, a bagged tree ensemble and a boosted tree ensemble make quite different assumptions about how predictors combine, and at n = 941 nothing separates them.

The reading is that the ceiling is in the data rather than in the choice of algorithm: **roughly a quarter of the variance in lapatinib sensitivity is recoverable from basal expression, and model selection does not move it.** Naming any one of the three as the best model would be reporting noise - the gap between first and third is smaller than the gap between the mean baseline and the lineage baseline, which is itself close to nothing.

**The MLP is the only learned model that sits apart**, 10.3% worse on RMSE than the random forest while still beating the mean by 4.3%. With 2,000 features against 941 samples and no architecture search, a network has far more parameters than the data constrains; this is the expected outcome, not a surprising one. It is reported rather than dropped, because a negative result from the most fashionable method is the one most worth stating.

Gradient boosting was run with `max_features="sqrt"`, which considers about 45 features at each split rather than all 2,000. That is a change from the planned defaults and a real change to the model, not only a speed setting - it adds randomness per split, as random forests do by default. It brought the fit to 14 seconds.

**The lineage confounder turned out to be weak.** Knowing only whether a cell line is haematological or solid gives r = 0.137 and an RMSE 1.0% better than predicting the mean - 1.9% of the variance. The lineage split is real and visible in the leading principal component, but it carries little of the predictive signal; the expression models are doing something substantially more than detecting tissue of origin. That conclusion is only available because the baseline was built and measured rather than assumed in either direction.

**The mean baseline's correlation is the scale for reading the others.** A constant prediction should correlate with nothing, and r = -0.063 is noise - but at n = 941 that noise reaches p = 0.052. Alongside the PCA result above, it is a second reminder in the same analysis that at this sample size a p-value near 0.05 establishes almost nothing on its own.

### Convergence

The first attempt used the planned `max_iter=5000` and produced `ConvergenceWarning: Objective did not converge` on every inner fit, with duality gaps of 0.14 to 0.49 against tolerances of 0.115 to 0.129 - close, but not converged. The figures above come from a re-run with `max_iter=50000`, `eps=1e-2` and `selection="random"`, which converged cleanly on every fit.

`tol` was deliberately left at its default. Raising it to 1e-3 would have pushed the tolerance above every observed duality gap and silenced the warnings without improving a single fit. Restricting the alpha path with `eps=1e-2` is a different matter: it removes the near-unregularised fits that both fail to converge and would never be selected by cross-validation at 2,000 features against 941 samples.

The non-converged count is reported in the table so that a clean run is visible as clean rather than assumed.

## Status

- [x] Repository and plan
- [x] Dose-response data downloaded and characterised
- [x] Expression data joined; 941 cell lines for lapatinib
- [x] Sensitivity by cancer type
- [x] PCA and the Broad/Sanger batch check; lineage confounder identified
- [x] Feature selection: 2,000 most variable genes; both targets retained
- [x] Elastic Net, lineage and mean baselines
- [x] Random forest, gradient boosting and MLP
- [ ] SHAP and target recovery
- [ ] v1.0

Results will be reported whichever way they come out, including if no model beats the baseline. Several GDSC drugs are not predictable from basal expression alone, and a negative result with its sample size stated is the useful finding in that case.

## How to run it

```bash
conda env create -f environment.yml
conda activate drug-response
jupyter lab
```

The analysis currently runs in Colab against the GDSC2 dose-response file and the Cell Model Passports RNA-seq matrix, both linked under Data above. The notebook is not yet committed; it is added when the model comparison is complete.

**Versions.** Every figure reported here was produced on Python 3.13.18, pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1 and scipy 1.16.3. `environment.yml` pins those versions rather than taking the latest, because unpinned it resolved to pandas 3.1.2 - a major release in which Copy-on-Write and the dedicated string dtype became the default - and to scikit-learn 1.9.1, three minor versions ahead of the one these results came from. Estimator defaults and solver details can change across such a gap, so the pinned file reproduces the run rather than approximating it. This was checked rather than assumed: on win-64 the pinned environment solves, every package resolves from conda-forge, and `pandas`, `numpy`, `scikit-learn`, `scipy`, `shap` and `matplotlib` all import, reporting exactly the versions above.

## License

MIT
