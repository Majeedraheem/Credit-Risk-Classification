# Credit Risk Classification | Evaluating Class Imbalance

I compared two logistic regression models in Python to see how oversampling the training data affects classification on a historical lending dataset.

**Main finding.** Oversampling reduced missed high-risk labels from **56 to 4**, while healthy loans incorrectly flagged increased from **102 to 116** on the same 19,384-record holdout.

![Holdout errors by model](Images/holdout-errors.svg)

| Training data | Balanced accuracy | High-risk precision | High-risk recall |
| --- | ---: | ---: | ---: |
| Original | 95.2% | 84.7% | 91.0% |
| Oversampled | 99.4% | 84.1% | 99.4% |

## How I checked it

I checked that the notebook applies oversampling to the training split and that both saved confusion matrices total 19,384 records, including 619 high-risk labels. I recalculated the metrics from those matrices. Balanced accuracy averages recall across the two classes. The comparison uses the saved notebook outputs.

## What this supports

The exercise shows how resampling changes the trade-off between missed cases and false alerts. A production evaluation would need data collected across time, leakage checks, calibration, and fairness assessment.

[Notebook](Starter_Code/credit_risk_resampling.ipynb)
