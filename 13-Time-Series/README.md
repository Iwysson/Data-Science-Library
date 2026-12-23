[← Library index](../README.md) · 13 / 20 · Intermediate

# Time Series

## Can a model beat the previous observation?

Use weekly counts 12, 14, 11, 16. At each step predict the last observed count. Compute mean absolute error for weeks 2 to 4.

**Check your reasoning**  
Absolute errors are 2, 3 and 5. The mean is 3.33 orders. A fair comparison uses identical forecast dates and horizons.

## Reference

[Forecasting: Principles and Practice](https://otexts.com/fpp3/)  
Hyndman & Athanasopoulos · 3rd edition


[Try the weekly orders notebook](../17-Applied-Analytics/weekly-orders.ipynb)

---

[Related topic · Applied Analytics](../17-Applied-Analytics/)
