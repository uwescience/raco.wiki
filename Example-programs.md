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

# Join acquisitions with investments

```python
Acq = SCAN(Acquisitions);
Inv = SCAN(Investments);

Funding = [FROM Inv EMIT company_permalink , SUM(raised_amount_usd) AS sum_raised_amount_usd];
Joined = [FROM Acq, Funding WHERE price_amount > 0 AND Funding.company_permalink == Acq.company_permalink EMIT price_amount, price_currency_code, sum_raised_amount_usd];

STORE (Joined, AcquisitionsProfit);
```