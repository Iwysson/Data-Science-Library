[← Library index](../README.md) · 06 / 20 · Intermediate

# Data Engineering

## Will a retry change the result?

For one daily partition, stage input rows, check uniqueness by order ID and load the same batch twice. Compare sorted rows and totals after each run.

**Check your reasoning**  
Both loads should yield identical results. Decide how a corrected order should be versioned before testing a conflicting batch.

## Reference

[Best Practices](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html)  
Apache Airflow · Documentation


[Try the weekly orders notebook](../17-Applied-Analytics/weekly-orders.ipynb)

---

[Related topic · Big Data](../10-Big-Data/)
