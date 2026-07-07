# Bitcoin Time-Series Forecasting

## Overview
This project explores time-series forecasting techniques applied to historical Bitcoin (BTC) price data. The primary goal is to establish robust evaluation pipelines and create baseline models before moving into complex deep learning architectures.

## Key Features
* **Data Preprocessing:** Handling chronological data splits without data leakage.
* **Baseline Modeling:** Implementation of a Naive Forecast ($y_{t} = y_{t-1}$) to serve as a benchmark for future Machine Learning models.
* **Environment:** Built and optimized for Google Colab with GPU acceleration support.

## Dataset
The data consists of historical Bitcoin prices. *(Note: Add a sentence here about where you got the data, e.g., Yahoo Finance, Binance API, Kaggle).*

## How to Run
1. Clone this repository:
   `git clone https://github.com/YourUsername/your-repo-name.git`
2. Install dependencies:
   `pip install -r requirements.txt`
3. Open `Time_Series_Forecasting.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

## Next Steps / Future Work
* Transform raw prices into stationary log returns.
* Implement statistical models (ARIMA/SARIMA).
* Train Deep Learning models (LSTM/Transformer) and compare their performance against the naive baseline.
