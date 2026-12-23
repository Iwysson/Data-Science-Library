[← Library index](../README.md) · 20 / 20 · Intermediate

# Kaggle Resources

## Does the validation split reflect the test set?

Outline one split for new customers and another for the next month of sales. Document the metric, seed, training cutoff and baseline before tuning.

**Check your reasoning**  
Separate customer IDs for the first task. For the second, train on earlier periods only and ensure every feature was known at the cutoff.

## Reference

[Cross-validation: evaluating estimator performance](https://scikit-learn.org/stable/modules/cross_validation.html)  
scikit-learn · User guide

## Experiment log

[Notebook documentation](https://www.kaggle.com/docs/notebooks) · [Practice notebook with synthetic data](../17-Applied-Analytics/weekly-orders.ipynb)

| Run | Evaluation period | Model | MAE in orders | Interpretation |
| --- | --- | --- | ---: | --- |
| A | Weeks 4–8 | Previous week | 3.20 | Reference |
| B | Weeks 4–8 | Three-week average | 2.87 | Lower error on five dates |

These are local practice results. For a competition, add the rules link, feature availability, fold scores and submission version. Check the competition’s sharing terms before publishing data or code.

---

[Related topic · Machine Learning](../07-Machine-Learning/)
