# Conformal Prediction for Safe Referral in Skin Lesion Classification

Team project for the AI in Health Technology course at Aalto University.

This notebook fine-tunes a ResNet-18 to classify skin lesion images into seven categories on DermaMNIST. It evaluates classification performance and compares confidence thresholds with four conformal prediction methods (LAC, APS, RAPS and Mondrian) for deciding which cases to refer to a clinician.

## Key findings

ResNet-18 on DermaMNIST, 100 random calibration/test splits, 90% target coverage:

- The base model reaches 82.2% test accuracy, but only 0.55 recall on melanoma.
- All four conformal methods reach about 90% average coverage.
- LAC covers only 72.6% of melanomas and leaves about 43 missed melanomas among accepted cases, while referring only 24.7% of cases.
- APS and Mondrian cover melanoma at 90% or more, but refer 89% and 100% of cases.
- A simple softmax-threshold baseline performs about the same as LAC (47 vs 43.1 missed melanomas).
- With this model, no method is both safe for melanoma and useful for triage. Coverage needs to be checked per class before clinical use.

## Data

The dataset (DermaMNIST from MedMNIST, based on HAM10000) is downloaded when the notebook runs. It is not included in this repository.

## How to run the notebook

1. Open the notebook in Google Colab.
2. Select a Python runtime. To run the training in reasonable time, a GPU runtime is recommended.
3. Run all cells in order. The first run requires internet access to download packages and the dataset.

## Figures and tables

Cell numbers count all cells from the top of the notebook, including Markdown cells.

| Cell | Figure or table | What it shows |
| --- | --- | --- |
| 10 | Accuracy curves (first figure) | Training and validation accuracy by epoch. |
| 10 | Loss curves (second figure) | Training and validation loss by epoch. |
| 13 | Classification report | Overall test metrics, followed by precision, recall, F1-score, and sample count for each diagnostic class. |
| 14 | Confusion matrix | Counts of test images for each combination of true and predicted diagnosis. |
| 16 | Confidence-based referral table | Acceptance rate, referral rate, accuracy among accepted cases, and counts of accepted and misclassified melanomas at each confidence threshold from 0.80 to 0.99. |
| 17 | Confidence-based referral plot | Accuracy among accepted predictions versus the proportion of test cases accepted, using the thresholds from cell 16. |
| 21 | Conformal prediction comparison | Compares LAC, Mondrian, APS, and RAPS on the original test split. Includes overall and melanoma coverage, average prediction set size, referral rate, and accuracy among accepted cases. |
| 23 | Repeated-split results (four tables) | One table per conformal method. Each reports the mean and standard deviation of performance metrics across 100 stratified calibration/test splits, including coverage for each diagnostic class. |
| 24 | Repeated-split summary table | Compares all four methods side by side, with one row per method and each metric reported as mean ± standard deviation across the 100 splits. |
| 25 | Class-wise coverage bar chart | Mean coverage across the 100 splits for each diagnostic class and method. The dashed line marks the 90% target. |
| 26 | Overall coverage histograms (one figure, four panels) | Each panel shows one method's distribution of overall test coverage across the 100 splits. All panels use the same bins and axes. The dashed line marks the 90% target. |

Conformal coverage is the proportion of cases for which the prediction set contains the true diagnosis.

## Contributions

- **Otto Rantala** — Creating the training function for the model
- **Matias Mononen** — Evaluating and optimizing the model
- **Manreet Nijjar** — Repeated splits and conformal analysis
- **AI tools** — AI tools were used in debugging to fix existing code as well as to generate some new functions. All AI-generated code was checked by authors.

## Report

The full project report is available on request.
