# Power BI Portfolio Project: Stage 2 - Data Modeling

Stage 1 produced the tables. This stage connects them into a **data model** in Power BI, finds where the model could not answer a business question, and fixes it.

The main fix: **`fact_sales` had no link to campaigns**, so there was no way to ask "did this campaign drive sales?". I closed that gap with a **bridge table**, a **baseline table**, and an **inactive relationship** used through `USERELATIONSHIP`, then tested whether the link actually works.

---

## At a glance

| | |
|---|---|
| Tools | Power BI model view, Power Query (M) for the helper tables, DAX (`USERELATIONSHIP`) |
| Starting point | The galaxy schema built in Stage 1 |
| Gap found | `fact_sales` could not be connected to `dim_campaign` |
| Fix | A daily bridge table (`promo_daily`) and a baseline helper (`baseline_daily`) |
| Outcome | The link works technically, but too few sales rows match to support uplift analysis |
| Decision | Uplift and revenue-per-spend analysis dropped and documented as a limitation |

---

## The data model

The tables from Stage 1 were connected so that each fact table filters through the shared dimensions.

![Full data model view](../images/stage2_model_overview.png)

> *Screenshot: the full model view in Power BI, showing all fact and dimension tables and their relationships.*

<!-- TODO: add a short note on relationship cardinality and filter direction, and on the security table / row-level security if you want it documented in this stage. -->

---

## The problem

- `fact_sales` holds sales at order line level, with a product and an order date, but **no campaign key**.
- `fact_promotion_coverage` holds a `campaign_key` and a `product_key`, but **no dates**.
- `dim_campaign` holds the campaign **start and end dates**.

A campaign applies to a **product during a date range**, so tagging a sale as "during a campaign" needs both the product and the date to match. I chose to fix this in Power Query rather than with DAX, so the model stays simple and the logic is visible in the data.

![Model before the campaign link](../images/stage2_model_before.png)

> *Screenshot: the model before the fix, with `fact_sales` having no path to `dim_campaign`.*

---

## Step 1 - Bridge table (`promo_daily`)

`promo_daily` turns each campaign into **one row per product per day** it was running. That gives it the same keys as `fact_sales` (product and date), so the two can be merged.

1. Start from the campaign-to-product pairs (`fact_promotion_coverage`).
2. Bring in each campaign's start and end date from `dim_campaign`.
3. Expand every campaign into a list of dates from start to end.
4. Expand that list into rows: one row per `campaign_key`, `product_key` and `date`.

The result is kept as `promo_table` (with dates). The old `fact_promotion_coverage` was **unloaded** from the model so there is a single source of truth.

![promo_daily query in Power Query](../images/stage2_promo_daily_power_query.png)

> *Screenshot: the `promo_daily` query and its applied steps.*

![promo_daily output preview](../images/stage2_promo_daily_output.png)

> *Screenshot: a preview of `promo_daily` showing one row per campaign, product and day.*

---

## Step 2 - Add `campaign_key` to `fact_sales`

`fact_sales` was merged with `promo_daily` on **product and order date**, and the matching `campaign_key` was expanded into `fact_sales`. Sales that happened during a campaign for a promoted product get the campaign key; all other sales are null, which is expected.

Before merging, I checked that **no campaigns overlap**, so a sale can never belong to two campaigns at once.

![Merge of fact_sales with promo_daily](../images/stage2_merge_fact_sales_promo_daily.png)

> *Screenshot: the merge dialog, `fact_sales` joined to `promo_daily` on product and date.*

---

## Step 3 - Baseline

To measure a campaign's effect, "during" sales need something to be compared with: a **baseline** of normal sales for the same product.

- The baseline window is **the same length as the campaign**, so the comparison is fair.
- Baseline start and end dates are fixed values stored **once per campaign in `dim_campaign`**, not repeated on every sales row.
- A second helper, `baseline_daily`, expands those windows into one row per campaign, product and day, the same way `promo_daily` works.
- `baseline_daily` is merged into `fact_sales` as a separate `baseline_campaign_key` column.

<!-- TODO: confirm the exact baseline rule used (e.g. the window directly before the campaign start, same number of days). -->

The baseline relationship to `dim_campaign` is **inactive**, and a measure using `USERELATIONSHIP` switches it on when needed. This lets `fact_sales` relate to `dim_campaign` in two ways (during the campaign and during its baseline) without creating an ambiguous model.

![Baseline columns in dim_campaign](../images/stage2_dim_campaign_baseline.png)

> *Screenshot: `dim_campaign` with the baseline start and end date columns.*

![Active and inactive relationships](../images/stage2_relationships_active_inactive.png)

> *Screenshot: model view showing the active campaign relationship and the inactive baseline relationship.*

---

## Step 4 - Checking whether it works

Both merges returned very few matches, so the question was whether the **method was broken** or the **data was thin**. I tested by splitting the match condition apart (counts are out of the 200 rows shown in the Power Query preview):

| Test | Matching rows |
|---|---|
| Product only | 59 |
| Date only | 34 |
| Product **and** date (the real condition) | about 4 |
| Baseline: product **and** date | about 3 |

![Merge tests](../images/stage2_merge_tests.png)

> *Screenshot: the product-only and date-only merge tests with their match counts.*

**Reading the result:**

- Product-only and date-only both match a reasonable number of rows, so the keys, data types and date logic are fine and the merge is **not broken**.
- The real condition needs the right product on a campaign day, and few sales satisfy both at once.
- The shortfall comes from the **size and shape of the data**, not from the query.

---

## Decision and limitation

I decided **not to build the campaign uplift analysis** (during vs baseline) or a trustworthy **Revenue per Spend** by campaign, because only a handful of sales rows fall inside a campaign for a promoted product, and even fewer inside the baseline windows. Any uplift figure built on so few rows would be noise and could mislead.

What I kept:

- The bridge table and `campaign_key` in `fact_sales`, so the model is ready for campaign analysis if more data is added.
- A campaign page in the dashboard built on engagement and budget measures that do not depend on the sales link.

**Limitation:** campaign sales are too few to support revenue per spend or baseline/uplift analysis in this dataset.

![Campaign page of the dashboard](../images/stage2_dashboard_campaign_page.png)

> *Screenshot: the campaign page of the dashboard (Campaign Engagement & Budget Efficiency).*

---

## What this stage shows

- **Data modeling:** connecting a galaxy schema, spotting a gap between two business processes, and fixing it with a bridge table.
- **Relationships:** active vs inactive relationships and `USERELATIONSHIP`.
- **Power Query (M):** helper tables that expand date ranges, and merges on more than one column.
- **Analytical judgement:** testing a result before trusting it, and dropping an analysis the data cannot support instead of showing a misleading number.

---

## What's next

With the model connected and campaigns linked to sales, the next stage is the analysis and dashboard built on top of it.

---

## Repository contents

| File | Description |
|---|---|
| `README_data_modeling.md` | This document |
| `../images/` | Screenshots referenced above |
