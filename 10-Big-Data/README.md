[← Library index](../README.md) · 10 / 20 · Advanced

# Big Data

## Why can one task delay an entire job?

Estimate the largest partition when one customer owns 60% of one million events and the data is partitioned by customer ID.

**Check your reasoning**  
At least 600,000 rows share a partition. Inspect the key distribution and compare partial aggregation with a direct group-by.

## Reference

[Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)  
Apache Spark · SQL documentation


---

[Related topic · Cloud Computing](../11-Cloud-Computing/)
