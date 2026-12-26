# House Price Data Analysis

Data cleaning, EDA, visualizations and price prediction using Python.

## Dataset
`data/kc_house_data_NaN.csv`: house sales in King County, USA (USD), from the course instructor's GitHub (GadeSagar/Smart_Real_Estate_Price_Analytics).

## Run
```bash
pip install -r requirements.txt
jupyter notebook House_Price_Data_Analysis.ipynb
```

## Key Insights
- Houses sold: 21,613; median price: USD 450,000
- Strongest correlations with price: sqft_living (0.70), grade (0.67), sqft_above (0.61)
- Waterfront median price is 3.1 times non-waterfront
- Top model features: grade, sqft_living, lat
- Best model: Random Forest (R2 0.85, mean absolute error USD 73,212)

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
