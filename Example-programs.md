# Empirical CDF

Does not work at the moment, because we cannot sort. 

```python
APPLY Counter(value) {
      [0 AS c];
      [c + 1 AS c];
      c;
};

AP = SCAN(AcquisitionsPrice);
NUM = [FROM AP EMIT COUNT(price)];
SAP = [FROM AP EMIT * ORDER BY price];
Result = [FROM SAP EMIT Counter(price)/*NUM AS percentile];

STORE (Result, AcquisitionsCDF);
```