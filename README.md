# econ5200-lab18-model-evaluation
# Model Evaluation: A Metric That Chose Itself

## Objective

Compare logistic regression, random forest, and gradient boosting on the same 3,000 simulated test rows to see how the choice of metric affects the model ranking.

## Methodology

- Compared accuracy, ROC AUC, average precision, and minimum cost.
- Used bootstrap intervals for individual scores and paired bootstrap intervals for differences between models.
- Used decision curves to compare net benefit across thresholds, including the 1/11 threshold implied by a 10:1 ratio of missed-case cost to false-alarm cost.
- Evaluated the same fitted models on a shifted test population.

## Key Findings

- Gradient boosting had the highest accuracy (0.8923) and average precision (0.7186). Random forest had the highest ROC AUC (0.8980), and logistic regression had the lowest minimum cost (0.4347 per row).
- The forest's ROC AUC lead over boosting was 0.0078, with a paired 95% interval of [0.0019, 0.0135]. Boosting's accuracy and average-precision leads over the forest were less certain.
- At the 1/11 threshold, logistic regression had a net benefit of 0.1339, compared with 0.0954 for treating everyone.

## Files

- [Lab 18 notebook](lab_ch18_diagnostic.ipynb)
- [Evaluation module](src/evaluation.py)

The notebook was run with scikit-learn 1.9.1. Its numerical check computes an independent paired-bootstrap reference from the fitted predictions to account for small differences from the course's fixed reference values.
