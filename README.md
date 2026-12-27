# House Price Data Analysis

Data cleaning, EDA, visualizations and price prediction using Python.

## Problem Statement
House prices depend on many features of a house. This project studies which features are related to price in the given sales data, and predicts price from those features.

## Dataset
`data/kc_house_data_NaN.csv`: house sales in King County, USA (USD), from the course instructor's GitHub (GadeSagar/Smart_Real_Estate_Price_Analytics).

## How the Code Solves It
1. **Load and inspect:** reads 21,613 rows and 22 columns, then checks missing values (bedrooms 13, bathrooms 10) and duplicate rows (0).
2. **Clean:** drops the index column, fills missing bedrooms and bathrooms with the median, changes a 33-bedroom record to 3 (assumed typing error), converts the date, and adds `house_age` and `renovated`.
3. **Explore:** plots price distribution, living area vs price, median price by bedrooms, grade, waterfront, view and condition, monthly median price, price by location, and a correlation heatmap.
4. **Model:** splits the data 80/20 and compares Linear Regression with Random Forest using R2 and mean absolute error on the test set.
5. **Summarise:** plots the top Random Forest features and saves the insights and model results in `outputs/`.

## Key Insights
- Houses sold: 21,613; median price: USD 450,000
- Strongest correlations with price: sqft_living (0.70), grade (0.67), sqft_above (0.61)
- Waterfront median price is 3.1 times non-waterfront
- Top Random Forest features: grade, sqft_living, lat

| Model | R2 | Mean Absolute Error (USD) |
|---|---|---|
| Linear Regression | 0.70 | 126,999 |
| Random Forest | 0.85 | 73,212 |

## Run
```bash
pip install -r requirements.txt
jupyter notebook House_Price_Data_Analysis.ipynb
```

## Limitations
One US county, about one year of sales. Correlation does not prove cause.

## Visualizations
![01_price_distribution](outputs/visualizations/01_price_distribution.png)

![02_area_vs_price](outputs/visualizations/02_area_vs_price.png)

![03_price_by_bedrooms](outputs/visualizations/03_price_by_bedrooms.png)

![04_price_by_grade](outputs/visualizations/04_price_by_grade.png)

![05_price_by_waterfront](outputs/visualizations/05_price_by_waterfront.png)

![06_price_by_view](outputs/visualizations/06_price_by_view.png)

![07_price_by_condition](outputs/visualizations/07_price_by_condition.png)

![08_monthly_price](outputs/visualizations/08_monthly_price.png)

![09_location_price](outputs/visualizations/09_location_price.png)

![10_correlation](outputs/visualizations/10_correlation.png)

![11_feature_importance](outputs/visualizations/11_feature_importance.png)

## Author
Karan Sawant
