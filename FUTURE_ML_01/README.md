# Sales & Demand Forecasting for Businesses

## Future Interns – Machine Learning Internship
**Task 1: Sales & Demand Forecasting**

### Project Overview
This project develops a Machine Learning model to forecast future sales using historical retail transaction data.

The objective is to help businesses understand sales trends and estimate future demand.

### Dataset
- Dataset: UCI Online Retail Dataset
- Records: 541,909
- Features include invoice date, quantity, unit price, product information and country.

### Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Random Forest Regression
- Jupyter Notebook

### Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Daily sales aggregation
4. Time-based feature engineering
5. Random Forest model training
6. Model evaluation
7. 30-day future sales forecasting
8. Feature importance analysis

### Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Project Structure
```text
FUTURE_ML_01/
├── DATA/
├── notebooks/
│   └── sales_forecasting.ipynb
├── outputs/
│   ├── daily_sales.csv
│   ├── 30_day_sales_forecast.csv
│   ├── sales_model.pkl
│   ├── model_metrics.csv
│   └── feature_importance.csv
├── requirements.txt
└── README.md
```

### How to Run
1. Install the required libraries:
   `pip install -r requirements.txt`
2. Open `notebooks/sales_forecasting.ipynb`.
3. Run the notebook cells sequentially.

### Expected Outcome
A machine learning-based sales forecasting system with historical sales analysis, model evaluation, future predictions and visual insights.

**Internship Organization:** Future Interns  
**Domain:** Machine Learning