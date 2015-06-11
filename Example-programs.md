# Empirical CDF

Does not work at the moment, because we cannot sort. 

```python
apply Counter(value) {
      [0 AS c];
      [c + 1 AS c];
      c;
};

AP = scan(AcquisitionsPrice);
NUM = [from AP emit count(price)];
SAP = [from AP order by price emit *]; -- order by does not yet work
Result = [from SAP emit Counter(price)/*NUM AS percentile];

store (Result, AcquisitionsCDF);
```

# Join acquisitions with investments

```python
Acq = scan(Acquisitions);
Inv = scan(Investments);

Funding = [from Inv
           emit company_permalink
              , sum(raised_amount_usd) as sum_raised_amount_usd];
Joined = [from Acq, Funding
          where price_amount > 0 and Funding.company_permalink == Acq.company_permalink
           emit price_amount, price_currency_code, sum_raised_amount_usd];

store (Joined, AcquisitionsProfit);
```

# DDOS attacks

Note: Assumes unsupported recursive syntax

```
--=================
-- Run this on MyriaX
--=================

-- syntactic sugar to ignore irrelevant attributes
flow = select src, dst, start, end from Ipflow

-- count the flows to dst starting in a given window
flowcount = select dst, count(src) as number_of_flows 
              from flow where 4:59 pm < start, start < 5:00 pm

-- a DDOS attack is a large number of flows
-- to one destination in a short time
DDOS = select dst 
         from flowcount where number_of_flows > 100k

-- A bot is any IP participating in an attack
bot = select src 
        from DDOS, flow where DDOS.dst = flow.dst

--=================
-- Run this on GEMS
--=================

-- a controller is anyone connected to a bot
controllers = select src 
                from flow, bot where flow.dst = bot.src

-- ...or anyone connected to another controller (excuse the recursion...)
controllers = select src 
                from flow, controllers where flow.dst = controllers.src

--================
-- Run this on MyriaX
--=================

-- master controllers connect to many controllers
master = select src 
           from flow, flowcount, controllers 
          where flow.dst = flowcount.dst 
            and number_of_flows > 20
```