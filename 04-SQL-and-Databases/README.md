[← Library index](../README.md) · 04 / 20 · Foundations

# SQL and Databases

## Can a join double revenue?

One order worth 80 has two shipment rows. Join on order ID and sum the order total. Repeat after reducing shipments to one row per order.

**Check your reasoning**  
The first sum is 160. The corrected sum is 80. SUM(DISTINCT amount) also drops legitimate orders when different IDs have equal amounts.

## Reference

[PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)  
PostgreSQL Global Development Group · Documentation


[Try the weekly orders notebook](../17-Applied-Analytics/weekly-orders.ipynb)

---

[Related topic · Data Engineering](../06-Data-Engineering/)
