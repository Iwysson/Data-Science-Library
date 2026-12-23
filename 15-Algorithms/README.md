[← Library index](../README.md) · 15 / 20 · Foundations

# Algorithms

## How much memory does deduplication need?

Process the sequence 5, 2, 5, 7, 2 once. Preserve the first occurrence of every ID using a set for membership and a list for order.

**Check your reasoning**  
The result is 5, 2, 7. For k distinct IDs the set needs O(k) entries. Describe what changes when the set no longer fits in memory.

## Reference

[Open Data Structures](https://opendatastructures.org/)  
Pat Morin · Online textbook


---

[Related topic · Python](../03-Python/)
