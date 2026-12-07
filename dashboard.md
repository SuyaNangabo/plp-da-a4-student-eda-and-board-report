# Duka Electronics H1 2026 Sales Dashboard

**Live dashboard (public view link):** https://datastudio.google.com/reporting/5e77fd41-2fcb-425c-bbac-f6a39ceb1b8e

Built in Looker Studio from `duka_dashboard_data.csv`, which is exported by `board_report.ipynb` with ISO dates (YYYY-MM-DD) so the date field is read correctly.

## What the dashboard shows

| Element | Content |
|---|---|
| Scorecards | Total revenue, number of orders (Count Distinct of order_id) and average order value (calculated field: SUM(revenue) / COUNT_DISTINCT(order_id)) |
| Trend | Monthly revenue from January to June 2026 |
| Breakdowns | Revenue by branch and revenue by product, sorted from largest to smallest |
| Controls | A date-range picker and a drop-down filter for channel, which update every chart |
| Design | Redberry (#8E0000) highlight colour, insight titles and a source line |

## Screenshots

### Full dashboard

![Full dashboard](screenshots/dashboard_overview.png)

### Filtered to the Online channel

![Dashboard filtered to Online orders](screenshots/dashboard_online_filter.png)

Source: Duka POS system, Jan–Jun 2026. The data is synthetic course data, so public link sharing is appropriate. Real customer data would never be shared this way.
