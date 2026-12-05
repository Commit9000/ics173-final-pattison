## Proposal

Track A

**Question:** Which months of a given year would likely need additional flights and why?

**Stakeholder:** An airline network planner using monthly visitor arrival volume forecasts to determine whether additional flights or flight schedule changes may be needed during specific periods in the year.

**Data sources:**
| # | Source | URL | How I get it (code or manual) |
|---|--------|-----|-------------------------------|
| 1 | DBEDT Visitor Arrivals by Air to Maui Island 2000-01 to 2026-10 |https://dbedt.hawaii.gov/economic/tourism-datawarehouse/| Download
| 2 | UHERO DATA: DBEDT Tourism - All scheduled airseats to Kahalui 2007-01-01 to 2026-10-01| https://api.uhero.hawaii.edu/dvw/series/airseat| API Pulled by code

**Plan:**
- Baseline: Seasonal Naive Baseline
- Model 1: Linear Regression
- Model 2: Gradient Boosting
- Metric: MAPE because it shows how large an error is relative to expected demand. An airline network planner would want to know deviations from expected demand to prepare possible changes in flight frequencies and schedules.

