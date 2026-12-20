# Predicting 30-day patient readmission

**Katlego Leroala** · Healthcare analytics · Python machine learning

If a hospital can make a limited number of follow-up calls, can discharge records help the team decide whom to phone first?

In a test sample of 600 admissions, the logistic regression model flagged **432 admissions and identified 125 returns**. Selecting the same number at random would identify about **124.6 returns on average**. The model offered no meaningful advantage for allocating calls.

[Project plan](02-Project-Planning/Readmission_Project_Plan.pdf) · [Python analysis](03-Data-Processing/Readmission.ipynb) · [Full report](04-Project-Presentation/Leroala_K_Readmission_Report.pdf)

![Black and gold project mind map](02-Project-Planning/Readmission_Project_Plan.png)

## The data

The BrightLearn teaching dataset covers 3,000 hospital admissions. Of these, 866 (28.87%) were followed by a return within 30 days. Each row represents an admission. The outcome does not distinguish planned returns from unexpected ones.

The audit found no missing values, duplicate rows or repeated record IDs. The [data overview](01-Project-Description-and-Raw-Data/Data_Overview.md) describes the fields. The course CSV and individual record previews are excluded from this repository.

## How the models were compared

1. **Reserve a test set.** A stratified split kept 2,400 admissions for development and 600 for final evaluation. Each training fold fitted its own preprocessing pipeline.
2. **Explore the predictors.** Group rates, box plots, statistical tests, mutual information and permutation importance showed weak individual associations with readmission.
3. **Select the inputs.** The models used age, admission type, length of stay, diagnosis count, blood pressure, blood sugar and previous admissions. The record ID had no predictive rationale. Gender was excluded because the evidence did not justify using a sensitive attribute.
4. **Compare models.** Five-fold cross-validation measured ROC-AUC against a majority-class baseline. Grid search tested tree depth and minimum leaf size for the decision tree and random forest.
5. **Estimate workload.** Logistic regression provided an interpretable example. A threshold of 0.48 was the highest tested cut-off that captured at least 70% of returns in out-of-fold training predictions.

## Test results

| Model | Threshold | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Majority baseline | 0.50 | 0.712 | 0.000 | 0.000 | 0.000 | 0.500 |
| Logistic regression | 0.50 | 0.530 | 0.299 | 0.468 | 0.365 | 0.498 |
| Logistic regression | 0.48 | 0.408 | 0.289 | 0.723 | 0.413 | 0.498 |
| Decision tree | 0.50 | 0.497 | 0.274 | 0.451 | 0.341 | 0.495 |
| Random forest | 0.50 | 0.572 | 0.284 | 0.318 | 0.300 | 0.482 |

The majority baseline achieved the highest accuracy by predicting no returns. It missed all 173 readmissions. Its precision is recorded as zero because it produced no positive predictions.

At 0.48, logistic regression missed 48 returns and flagged 307 admissions that had no recorded return. Its 72.3% recall came at the cost of flagging 72% of all admissions. The random forest showed the largest drop in ROC-AUC, from 0.840 in training to 0.482 in testing.

## Recommendation

Keep the existing follow-up process. Before reconsidering a model, distinguish planned and unplanned returns, collect information on recent emergency visits and discharge support, and validate on a later period. Compare the number of returns identified against the current process at the same daily call capacity.

## Tools and reproducibility

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Seaborn

The notebook includes aggregate outputs and charts. Reproduction requires authorised access to the original BrightLearn CSV. The analysis used random seed 42 and scikit-learn 1.8.0. The report includes references and an AI assistance declaration.
