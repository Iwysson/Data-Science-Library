[← Library index](../README.md) · 11 / 20 · Intermediate

# Cloud Computing

## What should survive a failed run?

Sketch a daily batch job with input storage, an isolated staging area and a published table. Mark permissions and retry boundaries.

**Check your reasoning**  
A failed transformation should leave the last successful table available. Specify a recovery test and the cost of retaining earlier versions.

## Reference

[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)  
Amazon Web Services · Architecture guide


---

[Related topic · Data Engineering](../06-Data-Engineering/)
