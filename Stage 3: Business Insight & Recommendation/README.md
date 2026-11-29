# Full Analysis: Commercial Operations Dashboard

[Back to the project summary](README.md)

A five-page Power BI report covering sales performance, profitability, product mix, campaign efficiency and order fulfilment. Each page answers one business question. This README summarises the findings and gives recommendations for each page.

![Executive Overview](images/01_sales_performance.png)

## Project overview

- **Tools:** Power BI Desktop, Power Query (M), DAX
- **Data model:** galaxy (fact constellation) schema with sales, targets, campaigns, inventory and order-process fact tables sharing common dimensions
- **Period covered:** February 2025 to October 2026 (20 months of sales, no records for August 2025)
- **Data source:** [add source]
- **Report file:** `Commercial_Operations.pdf`

| # | Page | Business question |
|---|------|-------------------|
| 1 | Sales Performance Overview | Are we hitting our targets, and where are we falling short? |
| 2 | Where Revenue Becomes Profit | Is our growth profitable, and where do we make or lose money? |
| 3 | Product Portfolio: Profitability | Which products and categories create value, and which should we rethink? |
| 4 | Campaign & Budget Efficiency | Which campaigns and channels deserve more budget? |
| 5 | Order-to-Delivery Processing | How efficiently do orders move through the process? |

## Executive summary

- **Targets:** Revenue of $526.6K is 95.4% of the $552K target. The miss is small and steady: 19 of 20 months finished below target.
- **Profitability:** Margin is healthy and improving (36.9% overall, up about 1 point year on year). Total profit is flat, but it moved between regions: Europe and Latin America gained, while Middle East and Asia Pacific each lost about 40%.
- **Products:** Electronics is the largest profit source (24%) but has a below-average margin, and its revenue is down about 32% against 2025.
- **Campaigns:** Black Friday takes 36% of spend for 7% of clicks, at $1.84 per click. Back to School and Spring Launch are the most efficient. Campaigns have no link to sales, so return on investment cannot be measured.
- **Operations:** Fulfilment is fast (2.75 days to ship, 8.5 to deliver) but payment is slow (32.8 days). Five orders are stuck in Processing, the oldest for 524 days.

## Priority recommendations

1. **Investigate the profit decline in Middle East and Asia Pacific** (about -40% each), the largest profit risk on the dashboard.
2. **Find out why Electronics revenue fell about 32%.** It is the biggest profit source, with a below-average margin.
3. **Resolve the five orders stuck in Processing** (four are open for more than five months) and review payment collection, starting with the Online Store channel.
4. **Test more budget on Display and Email campaigns** (Back to School, Spring Launch style) and review Black Friday's cost per click once campaign sales can be tracked.
5. **Revisit target-setting.** Targets sit above revenue in 19 of 20 months, so either recalibrate (about 5%) or find what holds sales back. Add region-level targets.
6. **Fix the data feeds:** one row per order in the order-process table, and a campaign-to-sales link.

---

## 1. Sales Performance Overview

**Business question:** Are we hitting our targets, and where are we falling short?

**Findings**

- Revenue is $526.6K against a $552K target: **95.4% achievement**, a gap of $25.4K.
- The shortfall is **steady, not concentrated**. 19 of 20 months are below target; only June 2026 beat it (+$133). Monthly misses range from 2% to 7% of target, about $1.3K on average.
- The gap is narrowing slightly: 2025 reached 95.1% (-$13.7K) and 2026 to October reached 95.7% (-$11.6K).
- The worst month depends on the measure. July 2026 is the largest in dollars (-$2.4K), but January 2026 is the weakest relatively (-7.0%).
- Target and revenue follow the same seasonal shape, so the issue is a consistent shortfall rather than seasonality.

**Recommendations**

- Review target-setting: recalibrate by roughly 5%, or investigate what keeps sales below plan every month.
- Report variance in both dollars and percent.
- Introduce region and channel targets so "where" can be answered below month level.

**Limitations**

- Targets exist at month level only, so target achievement should be read at total level. Regional performance can be shown as contribution to revenue, not against target.
- The data covers 20 months with no records for August 2025, and 2026 is incomplete.

![Sales Performance Overview](images/01_sales_performance.png)

## 2. Where Revenue Becomes Profit

**Business question:** Is our growth profitable, and where do we make or lose money?

**Findings**

- Profit margin rose from **36.45% (2025) to 37.40% (2026)**, a gain of about 0.95 points.
- Full-year revenue looks flat (-2%) because the two years cover different months. Comparing the **8 months present in both years**, revenue grew about 14% ($193.9K to $221.5K).
- Total profit is flat ($97.1K to $97.4K), but it shifted between regions:

| Region | 2025 profit | 2026 profit | Change |
|---|---|---|---|
| Europe | $10.6K | $29.6K | **+$19.0K** |
| Latin America | $10.3K | $18.1K | +$7.7K |
| North America | $20.6K | $16.9K | -$3.8K |
| Asia Pacific | $24.1K | $14.1K | -$10.0K |
| Middle East | $31.4K | $18.8K | **-$12.7K** |
| **Total** | **$97.1K** | **$97.4K** | **+$0.3K** |

- Middle East earned the most over both years combined ($50.2K), but in 2026 Europe leads.
- Margins are tightly grouped: Europe is highest (39.4%) and Latin America lowest (33.6%).

**Recommendations**

- Investigate why Middle East and Asia Pacific profit fell by about 40%.
- Learn what drove Europe's gains and whether they can be repeated.
- Review pricing and costs in Latin America, which has the lowest margin while growing quickly.
- Use like-for-like periods when reporting growth.

**Limitations**

- Year-over-year comparisons cover different months, so changes are approximate.
- The data shows what changed, not why.

![Where Revenue Becomes Profit](images/02_sales_profitability.png)

## 3. Product Portfolio: Profitability

**Business question:** Which products and categories create value, and which should we rethink?

**Findings**

| Category | Revenue | Profit | Margin | Revenue vs 2025 |
|---|---|---|---|---|
| Electronics | $130.9K | $47.3K | 36.1% | **-32%** |
| Apparel | $99.6K | $38.1K | 38.2% | +6% |
| Beauty | $75.2K | $28.5K | 37.9% | +24% |
| Sports | $77.2K | $28.3K | 36.6% | -13% |
| Home | $77.9K | $27.8K | 35.7% | **+32%** |
| Industrial | $65.9K | $24.6K | 37.3% | +9% |
| **Total** | **$526.6K** | **$194.4K** | **36.9%** | **-2%** |

*Revenue vs 2025 compares ten months of each year that are not the same months, so rates are approximate.*

- **Electronics** is the largest profit source (24%) but earns it through size, not margin: its margin is below the 36.9% average and its revenue fell by about a third.
- Category margins are tightly grouped (35.7% to 38.2%), so no category is a serious margin problem. Home is lowest but growing fastest.
- Profit is spread across many products: the top 5 make 24% of profit and the top 15 about 55%.
- The weakest products are small, not unprofitable. The 12 lowest-profit products together earn $6.5K (3.3% of profit), and 7 of them have above-average margins.
  - Low sales and low margin: Team M029 (29.0%), Skincare M030 (31.4%), Mens M003 (33.0%), Team M011 (34.2%)
  - Low sales but high margin: Fasteners M053 (44.0%), Kitchen M042 (42.5%), Kids M005 (41.0%)

**Recommendations**

- Understand why Electronics revenue fell before anything else, since it is the largest category with a thin margin.
- Review pricing and costs on the four low-margin, low-sales products.
- Promote the high-margin, low-sales products.
- Don't prune the product tail for profit reasons: it contributes about 3% of profit.
- Watch Home's margin as it scales.

**Limitations**

- Growth rates compare different months.
- The weakest-product list is sorted by profit, not margin, so other low-margin products with higher sales may exist.
- The Pareto chart shows the top 15 of about 60 products.

![Product Portfolio](images/03_product_performance.png)

## 4. Campaign & Budget Efficiency

**Business question:** Which campaigns and channels deserve more budget?

**Findings**

| Campaign | Channel | Spend | Budget used | Clicks | CTR | Cost per click | % of spend | % of clicks |
|---|---|---|---|---|---|---|---|---|
| Back to School | Display | $9,210 | 102% | 38,767 | 4.2% | $0.24 | 12% | 17% |
| Black Friday | Paid Search | $28,065 | 94% | 15,286 | 4.2% | **$1.84** | **36%** | **7%** |
| New Year Clearance | Email | $7,189 | 103% | 25,633 | 2.9% | $0.28 | 9% | 11% |
| Spring Launch | Email | $7,625 | 95% | 45,218 | 2.9% | **$0.17** | 10% | 20% |
| Spring Launch 2026 | Social | $12,144 | 101% | 53,405 | 3.1% | $0.23 | 15% | 24% |
| Summer Sale | Social | $14,608 | 97% | 45,435 | 2.9% | $0.32 | 19% | 20% |
| **Total** | | **$78,841** | **97%** | **223,744** | **3.2%** | **$0.35** | | |

- **Black Friday** is the least cost-efficient campaign. People click on it (tied for the best CTR), but each click costs about 7.5 times the average of the other campaigns.
- **Back to School** (Display) and **Spring Launch** (Email) are the most efficient.
- Overspending is small: three campaigns went over budget by 1% to 3% (about $540 in total). About $2.2K of the $81K budget went unspent, mostly on Black Friday ($1.9K).
- Cost per click by channel: Email $0.21, Display $0.24, Social $0.27, Paid Search $1.84.

**Recommendations**

- Test additional budget on Display and Email campaigns like Back to School and Spring Launch.
- Review Black Friday's cost per click, but check whether its clicks produce large orders before cutting it.
- Add campaign-to-sales tracking so return on investment can be measured.
- Plan budgets by season: campaigns are seasonal, so money cannot simply be moved between them.

**Limitations**

- There is no link between campaigns and sales, so these are efficiency measures, not return on investment.
- Each campaign ran on a single channel, so campaign and channel effects cannot be separated.
- Spring Launch (Email) and Spring Launch 2026 (Social) use different channels, so they are not a like-for-like comparison.

![Campaign & Budget Efficiency](images/04_campaign_effectiveness.png)

## 5. Order-to-Delivery Processing

**Business question:** How efficiently do orders move through the process?

**Findings**

| Stage | Average days |
|---|---|
| Order to payment | **32.84** |
| Shipping | 2.75 |
| Delivery | 8.53 |

- **Fulfilment is fast and payment is the slowest stage.** Payment takes about three times as long as shipping and delivery combined. No payment terms are available in the data, so it is unclear whether this counts as late.
- Of the **80 orders in the sales table**: 68 delivered (85%), 7 shipped (8.8%) and 5 still processing (6.3%).
- Channel differences are small. Online Store is slowest to pay (34.9 days), about 4 days behind the fastest channel, and each channel has only about 20 orders.
- Express orders do not appear faster than Standard in the charts (about 3.2 vs 2.6 days to ship, similar delivery times). This is read from charts and should be confirmed with exact figures.
- Five orders are stuck in Processing, four of them for more than five months (days counted to 31 October 2026, the end of the data):

| Order | Order date | Days open |
|---|---|---|
| ORD00043 | 2025-05-25 | 524 |
| ORD00077 | 2025-06-13 | 505 |
| ORD00061 | 2025-10-13 | 383 |
| ORD00018 | 2026-05-24 | 160 |
| ORD00039 | 2026-10-05 | 26 |

**Recommendations**

- Investigate the five stuck orders: they are either lost or never had their status updated.
- Get the payment terms and follow up on collections, starting with Online Store.
- Check whether Express actually delivers faster. If not, the priority label adds little.
- Add shipped-but-not-delivered orders to the attention list.
- Define each stage measure (what starts and ends it) in the data dictionary.

**Limitations and known data issue**

- **The order-process table contains duplicate rows for some orders.** About 30 rows share an order_id with another row, and the page 5 status chart totals 97 against 80 distinct orders in the sales table. As a result, order counts on this page (such as 85 delivered in the status chart) are slightly inflated. The copies differ by about a day, so the averages are expected to shift only slightly, but this was not quantified. The distinct-order counts above come from the sales table.
- Channel and priority comparisons rest on a small number of orders.

![Order-to-Delivery Processing](images/05_order_processing.png)

---

## Data quality notes and planned improvements

| Issue | Impact | Planned fix |
|---|---|---|
| Targets are monthly only | Cannot measure region or channel against target | Add region and channel targets |
| No campaign-to-sales link | Cannot calculate campaign ROI | Add campaign attribution to orders |
| Duplicate rows in the order-process table | Page 5 order counts are inflated | Keep one row per order in Power Query using Group By and rank (earliest order, ship and delivery dates), validated against sales order dates |
| No payment terms | Cannot tell whether 32.8 days is late | Add payment terms to the data |
| Different months in each year | Year-over-year growth is approximate | Compare like-for-like months, or wait for full years |

## Skills demonstrated

Data modelling (galaxy schema), DAX measures, Power Query (M), KPI and dashboard design, business storytelling, and data quality checks (reconciling totals across pages, finding duplicate rows, testing assumptions before drawing conclusions).
