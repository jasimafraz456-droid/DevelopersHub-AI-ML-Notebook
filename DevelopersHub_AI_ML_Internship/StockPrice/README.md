Task 2: Predict Future Stock Prices (Short-Term)
Objective

The goal of this task is to predict the next day’s closing price of a stock using historical stock data. This helps understand trends, patterns, and correlations in financial data and demonstrates regression modeling skills.

Dataset
Historical stock data for Apple Inc. (AAPL) was used.

Data includes columns: Open, High, Low, Close, Adj Close, and Volume.

Data can be downloaded directly using the yfinance Python library or manually from Yahoo Finance
.

Steps / Methodology

Data Loading

Loaded stock data from 2020-01-01 to 2025-01-01 using yfinance.

Feature Selection

Used Open, High, Low, and Volume as input features (X) to predict Close price (y).

Train/Test Split

Split data into 80% training and 20% testing, without shuffling (to preserve time order).

Model Training

Linear Regression model from scikit-learn was trained on the training data.

Prediction & Evaluation

Predicted closing prices on the test set.

Evaluated model performance using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

R² Score

Visualization

Plotted actual vs predicted closing prices.

Created a correlation heatmap to see relationships between features and the target.

Key Libraries Used

yfinance – to fetch stock data

pandas – for data manipulation

matplotlib & seaborn – for visualization

scikit-learn – for regression modeling and evaluation

Results

The Linear Regression model provides a simple baseline for predicting stock prices.

Visualization shows how well the predicted prices align with actual prices.

Feature correlation helps understand which variables most affect the closing price.

How to Run

Install required libraries:

pip install yfinance pandas matplotlib seaborn scikit-learn


Run the Python script or Jupyter Notebook.

The output includes:

Model evaluation metrics (MAE, MSE, R²)

Actual vs Predicted price plot

Correlation heatmap

Next Steps / Improvements

Use advanced regression models like Random Forest or Gradient Boosting for better accuracy.

Predict multi-day future prices using time series forecasting (ARIMA, LSTM).

Include more features such as technical indicators (SMA, EMA, RSI) for improved predictions.