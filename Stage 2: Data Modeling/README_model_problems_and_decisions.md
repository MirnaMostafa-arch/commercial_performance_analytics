# Data Modeling: Problems, Solutions and Decisions

This document covers the problems I ran into while building the data model, how I solved them, and what I decided to leave out. A short summary is at the end.

---

## The data model

The tables from Stage 1 were connected so that each fact table filters through the shared dimensions.

![Full data model view](../images/fulldatamodel.PNG)

> *Screenshot: the full model view in Power BI, showing all fact and dimension tables and their relationships.*
> 
---

## Problem 1: Linking Campaigns to Sales (Uplift Analysis)

### The goal

The campaign page of the dashboard needed to answer one question: **which campaigns were actually effective?**

The standard way to answer it is an **uplift analysis**. It compares the sales of a campaign's products *during* the campaign against the sales of the *same products* in a normal period without the campaign. The difference is the uplift, meaning the extra sales the campaign likely caused.

For the comparison to be fair, the normal period (the **baseline**) must match the campaign's length. A 10-day campaign needs a 10-day baseline.

Problem 1 appeared while trying to build this analysis.

### Step 1: Build the baseline window in `dim_campaign`

I created three custom columns in Power Query using **M language**, in this order:

1. `campaign_days`: the number of days each campaign ran
2. `baseline_start`: the start of the baseline window
3. `baseline_end`: the end of the baseline window, so the baseline lasts as many days as the campaign

I put these columns in `dim_campaign` because the dates have no repetition. There is one value per campaign, and they are fixed for each campaign.

I also checked that no campaigns overlap, so a single date never belongs to two campaigns.

> ![custom_column](../images/m_campaign)
> 
> ![custom_column](../images/m_base_start)
> 
>  ![custom_column](../images/m_base_end)
> 
>  **[Screenshot placeholder: M code for `campaign_days`, `baseline_start` and `baseline_end` in Power Query]**

### Step 2: Identify which products each campaign ran on

To measure the sales of the products a campaign was on, I used `fact_promotion_coverage`. It has two columns that connect a product to a campaign: the campaign key and the product key.

![Fact promotion coverage](../images/promocoverage_dilemma.PNG)

> **[Screenshot placeholder: `fact_promotion_coverage` showing campaign key and product key]**

### Step 3: Why that is not enough

`fact_promotion_coverage` says that product X is part of campaign Y. It does **not** say on which days.

If the model filtered sales by those products, it would return the product's sales across the whole year, as if the campaign were on all the time. Campaign sales and normal sales would be mixed together, and any comparison would be meaningless.

The model needs to tell a sale whether it happened while the campaign was on.

### Step 4: Expand the campaign into daily rows (`promo_daily`)

To fix this, I built a helper table, `promo_daily`. By merging `dim_campaign` to `promo_daily`, we now have the start date and end date columns of each campaign.

![Fact promo daily](../images/dimcampaign_merge_promodaily.PNG)

>  **[Screenshot placeholder: `promo_daily` table with `campaign_date`]**

I created a custom column called `duration` that calculates how long each campaign lasts using M code.
 
![Fact promo daily](../images/promodaily_mlang_custcol.PNG)

>  **[Screenshot placeholder: `promo_daily` table with `campaign_date`]**

It has one row per product per campaign per date, covering every day between the campaign's start and end dates. A sale can now be matched on **product and date**. If a sale's product and order date appear in this table, it happened during the campaign.

![Fact promo daily](../images/promodaily_finish.PNG)

>  **[Screenshot placeholder: `promo_daily` table]**

### Step 5: Do the same for the baseline (`fact_baseline_daily`)

Using the same technique, I built `fact_baseline_daily`. It expands each campaign's baseline window (`baseline_start` to `baseline_end`) into one row per product per date. This tags the baseline days, so campaign days can be compared with normal days.

![Fact baseline daily](../images/promobaseline_powerview.PNG)

>  **[Screenshot placeholder: `fact_baseline_daily` table]**

### Step 6: Merge the helper into `fact_sales`

I merged `promo_daily` into `fact_sales`, matching on `product_key` and `campaign_date`. Then I expanded the merged table to bring `campaign_key` into `fact_sales`. This was meant to tag each sale as "during a campaign" or not.

> ![Fact promo daily](../images/promodaily_merge.PNG)

> ![Fact promo daily](../images/promodaily_expand.PNG)


>  **[Screenshot placeholder: the merge step and the expanded `campaign_key` column]**

### Step 7: The result

`campaign_key` came out about **98% empty**. Only **4 rows** matched. The baseline merge was just as sparse, with about 3 matches.

`fact_sales` has 200 rows in total, so the campaign-to-sales link covers about 2% of sales.

![Fact promo daily](../images/98empty.PNG)

>  **[Screenshot placeholder: column profile of `campaign_key` showing the mostly empty column]**

### Step 8: Checking that the merge was not the mistake

To rule out an error in the merge, I went back to the merge step and tested each matching key separately:

| Merge test | Rows matched (out of 200) |
|---|---|
| `product_key` only | 59 |
| Date only | 34 |
| `product_key` and date together | about 4 |

Each key matches on its own, so the merge works. The overlap is small because few sales were for a campaign product on a campaign day.

![Fact promo daily](../images/test1_with%20product.PNG)

>  **[Screenshot placeholder: product-only merge test]**
>
> ![Fact promo daily](../images/test2_with%20date.PNG)

>  **[Screenshot placeholder: date-only merge test]**

### Conclusion

The low match count comes from the data, not from the model. Only a handful of campaign sales were recorded. A sample this small is too noisy and sparse to support reliable figures such as revenue per spend or baseline-vs-campaign uplift.

If more campaign sales were available, the model is ready for this analysis. The campaign and baseline helpers already tag every day, so only the data volume is missing.

---

## Problem 2: Connecting Order Status to the Order Process Table

### The goal

Page 5 of the dashboard analyses order-to-delivery processing. To do that, I needed to see **which stage each order in `fact_order_process` had reached**: processing, shipped or delivered.

### The obstacle

The status of each order lives in `dim_order_flags`, a junk dimension. `fact_order_process` has no flag column, so there is no key to connect the two tables directly.

The only table that holds both an `order_id` and a `flag_key` (the key pointing to `dim_order_flags`) is `fact_sales`. That left a gap in the model: status filters could not reach the order process data.

### The solution: a bridge table (`bridge_orders`)

I built `bridge_orders` as a small lookup table that links the two:

1. Created a reference of `fact_sales`, because it has the full order information and is already connected to `dim_order_flags` through `flag_key`.
2. Removed every column except `order_id` and `flag_key`.
3. Removed duplicates, leaving one row per order.

![bridge](../images/bridge_powerview.PNG)

>  **[Screenshot placeholder: `bridge_orders` in Power Query with its final two columns]**

### How it connects in the model

| Relationship | Cardinality | Key |
|---|---|---|
| `dim_order_flags` → `bridge_orders` | one-to-many | `flag_key` |
| `bridge_orders` → `fact_order_process` | one-to-many | `order_id` |

- `flag_key` repeats in `bridge_orders`, because many orders share the same status combination. That makes it many-to-one from the bridge to `dim_order_flags`.
- `order_id` is unique in `bridge_orders` (one row per order), but it can repeat in `fact_order_process`. That makes it one-to-many from the bridge to `fact_order_process`.

A filter on `dim_order_flags` now flows through `bridge_orders` into `fact_order_process`. This lets the page break orders down by processing, shipped and delivered.

![bridge](../images/bridge_connec.PNG)

>  **[Screenshot placeholder: relationship view showing `dim_order_flags`, `bridge_orders` and `fact_order_process`]**

### Why this design

- **No many-to-many relationship.** Connecting the tables through a unique key avoids ambiguous filtering.
- **No DAX needed.** The link is built in Power Query and the model, in line with keeping DAX to a minimum.
- **Reusable.** Any other flag in `dim_order_flags` can now filter the order process data too.

---

## Securing the Data: Row-Level Security by Region

### The goal

The dataset contains customer and address information from several regions. Not everyone who opens the report should see every region. I used **Row-Level Security (RLS)** so that the report is personalised to whoever opens it, and each person only sees the data for the region they are allowed to access.

### How it works

1. **Security table.** I built a `security` table from the `user_details` source table. It links each user to the region they are allowed to see.
2. **Connection to the model.** I connected the `security` table to the **region** column in `dim_customer`. Because the dimensions filter the fact tables, a filter on the region in `dim_customer` flows through to the sales data connected to it.
3. **Role with a DAX filter.** I created a security role that filters the `security` table to the person currently opening the file. The filter looks at the user's identity, so each person gets only the rows for their own region.

![rls](../images/rls_dax.PNG)

>  **[Screenshot placeholder: the DAX formula used in the security role]**

### Example: a user with access to the USA

When a user assigned to the USA opens the report, the filter limits `dim_customer` to USA customers. Every visual then shows only USA sales, and all other regions are hidden. They don't have to apply a filter themselves, because it is applied automatically.

![rls](../images/rls_view.PNG)

>  **[Screenshot placeholder: the report viewed as a USA user, showing only USA sales]**

### Why this design

- **Security lives in the model, not on the page.** A slicer can be changed by the viewer. A role can't, so users cannot switch to a region they shouldn't see.
- **One report for everyone.** I maintain one dashboard instead of one copy per region.
- **No extra work for the viewer.** The report is already personalised when it opens.

---

## Limitations

1. **Campaign sales are too few for campaign analysis.** Only about 4 of the 200 rows in `fact_sales` matched a campaign day for a campaign product. Revenue per spend and baseline-vs-campaign uplift are therefore not reliable, and I did not build them. See Problem 1.
2. **Duplicate rows in `fact_order_process`.** I found 30 duplicate rows. The copies are not identical: some have a later delivery date, and some have order and ship dates one day later. With no way to tell which copy is correct, I did not remove them. Order counts on page 5 may be slightly affected.
3. **Targets are monthly only.** `fact_target` has no region, so targets can be compared with sales by month but not by region.
4. **Small dataset.** `fact_sales` holds only 200 rows, so trends and comparisons should be read as indicative, not conclusive.
5. **Some visual polish was left out.** A few visuals on the dashboard (for example a waterfall chart and a labelled scatter plot) are not perfect, and the pages are tight on space for a page navigator.

## Decisions

| Decision | Why |
|---|---|
| Build the campaign link in Power Query instead of DAX | The goal was to keep DAX to a minimum and to show M language skills. |
| Put baseline dates in `dim_campaign` instead of a flag column in `fact_sales` | The dates are one value per campaign, with no repetition, and fixed for each campaign. |
| Use daily helper tables (`promo_daily`, `fact_baseline_daily`) | A date range cannot be a relationship, so each campaign was expanded into one row per product per day. |
| Keep the new `promo_daily` and unload the old `fact_promotion_coverage` from the model | The helper holds the product and date detail, so the old table is no longer needed in the model. |
| Drop the uplift analysis and document it here | The campaign sample (4 rows) is too small to give meaningful results. |
| Build page 4 on engagement and budget measures | These do not depend on matching sales to campaigns. |
| Build `bridge_orders` instead of a many-to-many relationship | A unique key keeps filtering clear and predictable. |
| Do not remove the duplicates in `fact_order_process` | Without a way to know which copy is correct, removing rows could hide real data. I documented it instead. |
| Apply RLS in the model instead of on the page | Viewers cannot change a role the way they can change a slicer. |
| Accept some visual imperfections | This is my first project, and I only fix issues that seriously affect the analysis. |

---

## Summary

- **Problem 1:** I tried to measure which campaigns worked. The model could not tell whether a sale happened during a campaign, so I built daily helper tables and merged them into the sales table. Only about 4 of 200 sales matched, which is too few. I dropped the uplift analysis and documented it as a limitation.
- **Problem 2:** The order status I needed for page 5 could not reach the order process table. I fixed it with a small bridge table that links the two through the sales table.
- **Security:** I used row-level security, so each person only sees the sales of their own region.
- **Limitations:** Few campaign sales, duplicate rows in the order process table, monthly-only targets, and a small dataset.
- **Takeaway:** The model is built to support these analyses. In two cases, the data itself set the limit.

---

## What's next

With the model connected and campaigns linked to sales, the next stage is the analysis and dashboard built on top of it.

---
