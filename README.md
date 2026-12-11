## Maui Island Visitor Arrivals Prediction Models

**Question:** Which months of a given year would likely need additional flights and why? 

**Stakeholder:** An airline network planner using monthly visitor arrival volume by air to Maui island forecasts to determine whether additional flights or flight schedule changes may be needed during specific periods in the year.
 
**Data sources:**
| # | Source | URL | How I get it (code or manual) |
|---|--------|-----|-------------------------------|
| 1 | DBEDT Visitor Arrivals by Air to Maui Island 2000-01 to 2026-10 |https://dbedt.hawaii.gov/economic/tourism-datawarehouse/| Download
| 2 | UHERO DATA: DBEDT Tourism - All scheduled airseats to Kahalui 2007-01-01 to 2026-10-01| https://api.uhero.hawaii.edu/dvw/series/airseat| API Pulled by code on December 4, 2026
 
## How to run
1. Open the notebooks in order
  - Final_Data_and_SQL.ipynb
  - 02_Final_notebook2.ipynb
  - FinalModels.ipynb
 
## Results
**| Model | Metric | Value |**

**| Seasonal Naive Baseline | MAPE | 10.5% |**

The seasonal naive baseline forecasts visitor arrivals to Maui island by air. It uses a one month lag, time trend and month dummies as its features.
The model scores a MAPE of 10.5% and an R^2 of -0.175. This means that using the last months visitor arrivals to predict the next month does not have the required context to predict visitor arrivals and seasonal trends compared to other models.

**| Linear Regression | MAPE | 3.6% |**

The linear regression prediction model forecasts visitor arrivals to Maui island by air. It uses a one month lag, time trend and month dummies as its features. This model scores a MAPE of 3.6%, with an R^2 of 0.794. However, the linear regression predicts less visitor arrivals for September than the actual data, as 2026 sees higher visitor arrivals for that month than previous years. The model's prediction of September visitor arrivals may also be skewed down from the post Lahaina fire period in which visitor arrivals were lower in September 2023.

**| Gradient Boosting | MAPE | 5.6% |**

The gradient boosting model performs minimally worse than the linear regression, with a MAPE of 5.6% and an R^2 of 0.613 using the same features as the linear regression model. The gradient boosting model builds 200 decision trees with a relatively slow rate of learning at 0.08 and shallow trees with a depth of 2. Out of the parameters tested, these had the best performance. This model consistently underestimates the drop in visitor arrivals around May, February and September.
 
## Ethics and limitations
This project uses monthly visitor arrival and airline capacity data for Maui Island to develop predictive models of tourism trends. Although the dataset does not contain personally identifiable information, such as names or travel dates, there are still ethical limitations to consider. One concern is historical bias in the dataset, since patterns in visitor arrivals from previous years may not reflect current conditions following major events like the COVID pandemic or the 2023 Lahaina wildfires. Relying too heavily on historical trends could cause prediction models to overlook lasting changes in visitor numbers and demand. Inaccurate predictions for Airline network planning could lead to an underallocation of flights that could delay traveler’s plans and congest airports, or an overallocation of flights that could lead to lost profits for airline companies from empty seats. Another limitation is the models were only trained on visitor arrivals by air to Maui island as a whole and not individual airports. Moreover, the model does not account for other metrics related to tourism, such as length of stay or traveler satisfaction. As a result, these models provide insight into one area of flight demand to Maui and decisions regarding airline network planning should use a variety of models and data records for a holistic view of flight demand. 

## Video
https://docs.google.com/videos/d/1Pl-Xe0PjfTLR8MGLfV4hqDMalIP2E4mHvLAmoeTacq8/play?usp=sharing
 
## AI use
Tool, prompts, and what I changed.
- Gemini AI used to discover command needed for dual graph plotting
    - "plt.subplots()"
    - "ax1.set_xlabel"
    - "ax1.set_ylabel"
    - "ax2 = ax1.twinx()"
- Gemini AI used to create comparison table from model performance metrics
    - "comparison_data = {
    'Model': ['Seasonal Naive Baseline', 'Linear Regression', 'XGBoost Regressor'],
    'MAE': [21462, 7519, 11177],
    'RMSE': [24508, 10270, 14061],
    'MAPE': ['10.5%', '3.6%', '5.6%'],
    'R² Score': [-0.175, 0.794, 0.613]
}"


