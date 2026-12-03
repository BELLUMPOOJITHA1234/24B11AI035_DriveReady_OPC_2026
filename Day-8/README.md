# Day 8 – GreenMate Predictive Plant Demand Forecasting

## Objective
To build a Machine Learning system that analyses historical customer orders and estimates future demand for nursery plants.

## Technologies Used
- Python
- Google Colab
- Google Sheets
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Linear Regression

## Features Implemented

1. Historical customer order analysis.
2. Monthly plant demand calculation.
3. Demand visualization.
4. ML feature preparation.
5. Linear Regression model training.
6. Model performance evaluation using MAE and R².
7. Actual vs Predicted demand chart.
8. Future plant demand prediction.
9. Demand-based stock recommendations.
10. Current stock vs predicted demand visualization.

## Working Process

1. Connect to Google Sheets.
2. Retrieve customer order history.
3. Filter confirmed orders.
4. Calculate monthly demand for each plant.
5. Convert plant names and dates into numerical features.
6. Train a Linear Regression model.
7. Evaluate model performance.
8. Predict demand for future months.
9. Compare predicted demand with available stock.
10. Generate stock recommendations.

## Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict numerical values based on input features.

In GreenMate, it estimates monthly plant demand using plant type and time-related features.

## Evaluation Metrics

- MAE – Measures the average absolute prediction error.
- R² Score – Measures how well the model fits the training data.

Note: Evaluation in this beginner implementation uses training data. Reliable future forecasting requires more historical data and testing on unseen months.

## Learning Outcomes

- Learned how to prepare historical order data.
- Understood feature engineering.
- Implemented a Linear Regression model.
- Evaluated regression performance.
- Created future demand predictions.
- Connected ML predictions to inventory recommendations.

## Future Enhancements

- Collect more historical order data.
- Use time-series forecasting.
- Compare multiple ML algorithms.
- Improve prediction accuracy.
- Build an interactive demand forecasting dashboard.

## Conclusion

GreenMate now includes an experimental plant demand forecasting system that uses historical customer orders to estimate future demand and support nursery stock planning.
