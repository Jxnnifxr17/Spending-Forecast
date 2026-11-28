# Report: Forecasting Spend and Segmenting Spenders

**Dataset:** UCI Online Retail II, a UK online gift-ware retailer, 1 Dec 2009 – 9 Dec 2011 **Question:** How much will customers spend next month, and what types of spenders make up the customer base?

---

## 1\. Summary

- **December 2011 spend is forecast at about £1.19M** (≈80% range £1.09M – £1.28M). This is the retailer's second-biggest month of the year, behind November.  
- The business is **highly seasonal**: spend roughly doubles from the summer baseline into November (£1.46M in Nov 2011 vs a £0.66M Jan–Aug 2011 average).  
- Spend is **extremely concentrated**. 22.5% of customers (the "Big Spenders") generate **75% of spend**, and the top 10% of customers alone account for 64%.  
- Five spender types emerge. Only a small group, the **Deal Hunters (3.4% of customers)**, buys mainly below the usual price of a product.

## 2\. Data and cleaning

Raw data: 1,067,371 transaction lines. After removing cancellations (invoices starting with "C"), non-positive quantities or prices, and non-product codes (postage, bank charges, manual adjustments), **1,037,380 lines and £20.1M of spend** remain across 39,533 invoices.

Customer ID is missing on about 13% of spend (guest checkouts). These lines count toward the total forecast but cannot be assigned to a spender type. The partial final month (December 2011, data ends on the 9th) was excluded from training because it is the month being forecast.

## 3\. Spend over time

![Monthly spend](figures/01_monthly_spend.png)

- Monthly spend sits between £0.5M and £0.8M from January to August, then climbs through autumn: £1.03M (Sep), £1.11M (Oct), **£1.46M (Nov 2011\)**.  
- The pattern repeats across both years (Nov 2010 was £1.44M), which is why a seasonal approach works so well here.  
- Year over year, September to November 2011 was **about 5.6% higher** than the same months of 2010 (£3.60M vs £3.41M), so underlying growth is modest.

## 4\. Forecast

Four methods were compared on a rolling one-month-ahead backtest over the last six months:

| Model | MAPE |
| :---- | :---- |
| **Seasonal naive** (same month last year) | **6.3%** |
| Growth-adjusted seasonal naive | 7.9% |
| Damped-trend ETS | 11.6% |
| ARIMA(1,1,1) on log spend | 14.9% |

The simple seasonal baseline won. With only \~23 months of data, flexible models cannot learn the seasonal cycle and miss the autumn ramp (the ETS and ARIMA forecasts for November were £1.13M and £0.98M against an actual £1.46M). Full seasonal models (Holt-Winters, SARIMA) failed to fit or diverged and were dropped.

**Forecast for December 2011: £1,188,085**, with an 80% range of **£1.09M – £1.28M** (±1.28 × backtest RMSE of about £74k).

**How to read this number:**

- Seasonal naive means "December 2011 ≈ December 2010." Applying the recent \+5.6% year-over-year growth instead gives roughly **£1.25M**, which is inside the range. The truth is likely between the two.  
- December is lower than November in both the data and the forecast, which is consistent with the retailer shipping less in the run-up to Christmas, but this pattern rests on **a single prior December**, so confidence is lower than the backtest MAPE suggests.

## 5\. Spender types

Customers with an ID (5,853) were described with seven features: recency, frequency, total spend, average basket size, share of cheap items (under £2), number of distinct products, and a **sale-hunter score**. Because the data has no discount field, the sale-hunter score is a proxy: the share of a customer's lines bought at least 15% below that product's median price. Features were log-transformed and standardized, then clustered with K-Means (k \= 5).

![Spender types](figures/03_spender_types_pca.png)

| Type | Customers | % of customers | % of spend | Median profile |
| :---- | :---- | :---- | :---- | :---- |
| **Big Spender** | 1,318 | 22.5% | **75.1%** | 12 orders, £4,570, 169 products, last order 17 days before the snapshot |
| **Loyal Regular** | 2,233 | 38.2% | 17.9% | 3 orders, £1,109, 58 products, last order 89 days before |
| **Deal Hunter** | 198 | 3.4% | 3.2% | 2 orders, £557, only 7 products, 60% of lines below usual price, 88% cheap items |
| **Impulse Buyer** | 1,134 | 19.4% | 1.9% | 1 order, £258, cheap items, \~1 year since last order |
| **Ghost** | 970 | 16.6% | 1.9% | 1 order, £289, \~1 year since last order, few cheap items |

**Findings:**

1. **Big Spenders are the business.** They place about one order every two months, buy a broad range (169 products), and bought recently. Losing a handful would move the total.  
2. **Loyal Regulars are the growth pool.** They are the largest group, placed about three orders over the two years, and have spent about a quarter of what Big Spenders have. Their median recency of 89 days suggests many are drifting.  
3. **"It was on sale so it's basically free" is a niche behavior.** Deal Hunters are 3.4% of customers and 3.2% of spend, and they concentrate on a very narrow set of products (median 7). Everyone else buys near the usual price (a median of 3% or less of lines in the other four groups). Discounting is not what drives this retailer's volume.  
4. **More than a third of customers (Impulse Buyers \+ Ghosts) bought once and generate under 4% of spend.** Any retention effort aimed at them should be cheap and automated.

## 6\. Forecast by spender type

The same method was applied to each type's monthly spend (December 2011 forecast):

| Type | Forecast |
| :---- | :---- |
| Big Spender | £710k |
| Loyal Regular | £129k |
| Deal Hunter | £16k |
| Ghost | £13k |
| Impulse Buyer | £8k |
| **Total (customers with an ID)** | **£878k** |

This is lower than the £1.19M total because it excludes guest checkouts, which were 26% of December 2010 spend (versus 13% over the whole period). Segments were fit on the full period, so these figures are descriptive rather than a true out-of-sample forecast.

## 7\. Recommendations

- **Plan stock and staffing for about £1.1M–£1.25M in December**, with the upside case closer to the growth-adjusted number.  
- **Protect Big Spenders first:** account-level service, early access to stock in the autumn peak, and monitoring for any slowdown in order frequency.  
- **Re-engage Loyal Regulars before they lapse.** A reminder around the 60–90 day mark targets the group that is both large and recoverable.  
- **Do not build strategy around discounts alone.** Use targeted offers for the narrow product categories Deal Hunters buy rather than broad promotions.  
- **Keep spend on one-time buyers low and automated.**

## 8\. Limitations

- **Short history:** 23 full months; seasonal models cannot be validated on more than one prior December.  
- **Proxy for sales:** the sale-hunter score is price-based, not actual promotion data. A customer buying a low-priced variant could be flagged as a deal hunter.  
- **Likely mix of businesses and individuals:** many customers may be resellers, so "spender type" describes buying behavior, not demographics.  
- **Cluster choice:** k \= 5 was chosen for interpretability; silhouette scores are higher at smaller k, so the boundary between Impulse Buyers and Ghosts in particular is soft.  
- **Uncertainty interval:** based on only six backtest points, so it is approximate.

## 9\. Next steps

- Check the forecast against the first nine days of December 2011 that are in the file.  
- Add a customer-level model (e.g. probability of purchasing next month) on top of the segments.  
- Test more clusterings (Gaussian mixture, hierarchical) and compare stability.