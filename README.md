# Commercial Operations Dashboard | Power BI Data Modeling & Analysis Project

A five-page Power BI report that answers five business questions about sales, profit, products, marketing and order fulfilment, with findings and recommendations for each.

![Dashboard overview](images/overview.jpg)

**Tools:** Power BI Desktop, Power Query (M), DAX, galaxy schema (sales, targets, campaigns, inventory, order process)
**Period:** Feb 2025 to Oct 2026

## What the analysis found

| Question | Answer |
|---|---|
| Are we hitting our targets? | Not quite: 95.4% of target ($526.6K vs $552K). The miss is small and steady, with 19 of 20 months below target. |
| Is our growth profitable? | Yes: margin rose about 1 point to 37.4%. Total profit is flat, but Europe (+$19.0K) and Latin America (+$7.7K) gained while Middle East (-$12.7K) and Asia Pacific (-$10.0K) fell. |
| Which products create value? | Electronics earns the most profit (24%) at a below-average margin, and its revenue fell about 32%. Category margins are tightly grouped (35.7% to 38.2%). |
| Which campaigns deserve more budget? | Back to School and Spring Launch are the most efficient. Black Friday takes 36% of spend for 7% of clicks ($1.84 per click). Campaigns have no link to sales, so ROI can't be measured. |
| How efficiently do orders move? | Shipping takes 2.75 days and delivery 8.5, but payment takes 32.8. Five orders are stuck in Processing, the oldest for 524 days. |

## Top recommendations

1. Investigate the profit decline in Middle East and Asia Pacific (about -40% each).
2. Find out why Electronics revenue fell, since it is the largest profit source.
3. Resolve the five stuck orders and review payment collection.

## Dashboard
- [Executive summary deck] (Commercial_Operations_Review.pdf)
- [Dashboard PDF](Commercial_Operations.pdf)
- [Dashboard PowerBI Destktop](Commercial_Operations.pbit)

## Dig deeper
- [Step-by-step transformation walkthrough](Stage%201%3A%20Data%20Transformation/): the cleaning and shaping steps in Power Query, the issues found in the raw data, how each was handled, and any known data quality limitations
- [Data model breakdown](Stage%202%3A%20Data%20Modeling/): the galaxy schema design, fact and dimension tables, relationships and cardinality, and the reasoning behind key modeling decisions
- [Full page-by-page analysis](Stage%203%3A%20Business%20Insight%20%26%20Recommendation/): findings, recommendations, limitations and known data issues for each page


## Author

Mirna Mostafa | [[LinkedIn](https://www.linkedin.com/in/mirna-mostafa-101169404/)] | msmeansbusiness@gmail.com
