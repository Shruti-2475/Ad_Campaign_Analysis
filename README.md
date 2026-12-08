# Ad Campaign Performance Analysis (Excel)

An interactive Excel dashboard and written analysis of paid-advertising performance across 5 channels and 13 campaigns. The project cleans a messy export, calculates the core advertising KPIs (CTR, CPC, CPA, ROAS), finds where budget is working and where it is wasted, and recommends a budget reallocation.

> **Data note:** the dataset is **synthetic**, generated for portfolio purposes. It is not real company data, so all findings and the revenue estimate are illustrative.

**Tools:** Microsoft Excel (formulas, conditional formatting, charts, data validation) | **Skills:** data cleaning, KPI analysis, dashboard design, business storytelling

## Dashboard preview

![Dashboard](screenshots/dashboard.png)
![Insights](screenshots/insights.png)

## Business question

A marketing team spends about **$661K over 60 days** across Google Search, Facebook, Instagram, YouTube and Email. Which channels and campaigns deserve more budget, which should be cut or fixed, and how much revenue could be gained by moving money without raising total spend?

## Dataset

| Item | Detail |
|---|---|
| Grain | One row per campaign per day |
| Period | 60 days (Oct 1 to Nov 29, 2026) |
| Scope | 5 channels, 13 campaigns |
| Columns | date, channel, campaign, impressions, clicks, spend, conversions, revenue |
| Raw file | 800 rows, with deliberate quality problems added (below) |
| Clean file | 768 rows |

Files are in `data/`: `ad_campaign_raw_messy.csv` and `ad_campaign_clean.csv`.

## Approach

1. **Clean the data** (DataCleaning sheet)
   - 20 duplicate rows found with an expanding `COUNTIFS` and removed.
   - 72 rows with inconsistent channel or campaign names (case, extra spaces) standardised with `TRIM` + `MATCH` against a lookup list.
   - 12 rows with missing spend, conversions or revenue removed.
   - Reconciled: 800 raw rows minus 32 removed = 768 clean rows (check cell shows OK), plus four validation checks that all pass.
   - Without cleaning, spend would be overstated by about 3.7%.
2. **Calculate KPIs** with `SUMIFS` by channel, campaign, week and weekday.
3. **Analyse** efficiency, cost, traffic quality, stability over time and weekday patterns.
4. **Model a budget reallocation** with editable assumptions and a sensitivity grid.
5. **Present** the results in an interactive dashboard and a written Insights sheet.

## Key findings

- **Overall:** $661,455 spend produced $2,641,433 revenue, a blended **ROAS of 3.99x**.
- **Google Search drives the account:** 71% of spend, 78% of revenue.
- **Email is the most efficient channel but small:** about 54x ROAS on 0.7% of spend (CPA $1.30 vs $15.37 blended). It is limited by list size, not budget.
- **Three campaigns lose money after ad cost** (Instagram Influencer and both YouTube campaigns): ROAS under 1x, using $45,849 (6.9% of spend), losing about $25K net of ad cost.
- **A middle tier (1x to 2x ROAS) uses 12.1% of spend.** These need testing and fixing, not only cutting.
- **Cost per conversion varies about 160x** across campaigns ($1.26 to $205.64).
- **YouTube has a conversion problem, not a traffic problem:** 0.29% of clicks convert vs 5.92% overall.
- **Performance is stable:** ROAS 3.99x in the first 30 days vs 4.00x in the last 30, so no sign of ad fatigue.
- **No meaningful weekday pattern:** per-day averages differ by only 9%. (Raw totals showed 22%, but that was a calendar artifact: a 60-day window has more Thursdays to Sundays than Mondays to Wednesdays.)

## Recommendations

| Priority | Action | Estimated impact |
|---|---|---|
| High | Move 30% of budget from campaigns under 2x ROAS into campaigns at 4x or above (Brand Search, Generic Search, Email), in steps | About +$107.7K revenue (+4.1%) at the same total spend |
| High | Pause or rebuild Instagram Influencer and both YouTube campaigns for 4 weeks | Frees about $45.8K |
| Medium | A/B test new creative and audiences on Broad Prospecting, Reels and Stories | Upside of about $64K if all reached 2x ROAS |
| Medium | Grow the email list | Lifts the most efficient channel |
| Low | Add assisted-conversion tracking before final cuts to awareness channels | Avoids undervaluing YouTube |

The sensitivity grid (Reallocation sheet) shows the move stays positive even if extra spend earns only 40% of a campaign's average ROAS.

## Workbook guide

| Sheet | Purpose |
|---|---|
| **Dashboard** | Channel dropdown, 6 KPI cards, 8 charts, formula-driven captions |
| **Insights** | Executive summary, 8 findings, 5 recommendations, limits |
| **Channels / Campaigns** | KPI tables with Scale / Maintain / Cut labels |
| **Trends** | Weekly trend and weekday pattern (respond to the dropdown) |
| **Reallocation** | Editable assumptions, budget shift, sensitivity grid |
| **DataCleaning** | Issue log, reconciliation, validation checks |
| **Raw_Data / Clean_Data** | Data as received (with flags) and the cleaned version |
| **About / Lists** | Definitions and helper lists |

**How to use:** on the Dashboard, pick a channel in the yellow cell and the KPI cards, weekly trend and weekday chart update. On Reallocation, change the yellow assumption cells and every sheet recalculates.

## Metric definitions

| Metric | Formula | Meaning |
|---|---|---|
| CTR | clicks / impressions | How often an ad is clicked |
| CPC | spend / clicks | Cost of a visit |
| CPA | spend / conversions | Cost to acquire one conversion (lower is better) |
| ROAS | revenue / spend | Revenue per $1 of ad spend; below 1.0x the campaign does not cover its ad cost |
| Conversion rate | conversions / clicks | Quality of the traffic |

## Limitations

- Data is synthetic. Treat findings as a demonstration of method, not real business results.
- Revenue is not profit: there are no product costs or margins in the data.
- Attribution is last-click, which favours Search and Email over awareness channels like YouTube.
- 60 days is too short to see seasonality.
- The reallocation estimate depends on a diminishing-returns assumption (extra spend earns 60% of average ROAS), which is editable and tested in the sensitivity grid.

## Repository structure

```
ad-campaign-analysis/
├── Ad_Campaign_Analysis.xlsx
├── data/
│   ├── ad_campaign_raw_messy.csv
│   └── ad_campaign_clean.csv
├── screenshots/
│   ├── dashboard.png
│   └── insights.png
└── README.md
```

## Next steps

- Repeat the analysis on a real public marketing dataset.
- Add a PivotTable view with slicers.
- Add profit (margin) data to move from ROAS to true profitability.
- Add multi-touch attribution to value awareness channels fairly.

## Author

**Shruti Dongare** | [LinkedIn](https://www.linkedin.com/in/shruti-dongare-3480a4367/) | dongareshruti669@gmail.com
