[← Library index](../README.md) · 17 / 20 · Intermediate

# Applied Analytics

## Which operational metric changes the decision?

Compare order volume and revenue across weeks. Identify which one better describes warehouse workload and what extra information staffing would require.

**Check your reasoning**  
A large purchase can raise revenue without adding a dispatch. Units per order, handling time and delivery deadlines can change the staffing decision.

## Reference

[Online Retail](https://archive.ics.uci.edu/dataset/352/online%2Bretail)  
UCI Machine Learning Repository · Dataset

## Run a complete example

[Weekly orders · Python and SQLite](weekly-orders.ipynb) uses synthetic data embedded in the notebook. Open it in Jupyter with a Python 3 kernel and select **Run All**. The saved output is also available directly on GitHub.

The exercise starts with 136 rows. It removes two exact repeats, rejects conflicting updates in a separate test and excludes eight cancellations from the dispatch counts. The remaining 126 paid orders cover eight weeks. The UCI dataset above is an optional extension.

## Transfer the method

| Domain | Observation | Quality check | Decision |
| --- | --- | --- | --- |
| Retail | One order ID | Detect repeated events | Plan dispatch capacity |
| Solar energy | One plant and day | Flag missing meter readings | Prioritize inspections |
| Operations | One service request | Reconcile reopened tickets | Allocate staffing by shift |

A missing meter reading and a confirmed zero have different meanings. A reopened ticket may represent new work. Adapt the unique key and counting rules before reusing the query.

---

[Related topic · Theses and Dissertations](../19-Theses-and-Dissertations/)
