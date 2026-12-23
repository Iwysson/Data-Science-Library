[← Library index](../README.md) · 12 / 20 · Foundations

# Data Visualization

## Which comparison should a chart support?

Chart eight weekly order counts, then add a one-step forecast. Label both series directly and use a common vertical scale.

**Check your reasoning**  
Leave the first forecast blank when prior history is unavailable. A zero would imply a prediction the model never made.

## Reference

[Fundamentals of Data Visualization](https://clauswilke.com/dataviz/)  
Claus O. Wilke · Online book

## Worked example

![Observed order counts and the previous-week baseline](weekly-orders.svg)

The first forecast starts in week 2. The solid line shows the eight observed values, and the dashed line shows the prior week’s count. The largest absolute error is five orders in week 4. [Run the calculation](../17-Applied-Analytics/weekly-orders.ipynb).

---

[Related topic · Time Series](../13-Time-Series/)
