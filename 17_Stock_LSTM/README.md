# Stock Price Forecasting with LSTM: Tomorrow's Opening Price of Google Stock

This project forecasts the next day's opening price of Google stock with LSTM models. The data is the Google Stock Price dataset used in class: 1,278 trading days, January 2012 to January 2017. Models train on 2012–2015 and are tested on 2016 to January 2017 (272 days). The scaler is fitted on the training period only.

Reference: "Stock Price Prediction with LSTM Neural Network" by Aman Kharwal, from the assignment's project list.
- It uses the same day's Open, High, Low and Volume to predict the same day's Close.
- The data is not scaled and the split is random.
- The model is LSTM(128) → LSTM(64) → Dense(25) → Dense(1), trained with batch size 1 for 30 epochs.
- Its Apple data comes from Yahoo Finance, which is not reachable here, so the same method is applied to the Google data.

## Data issue found

The closing prices before 27 March 2014 are not adjusted for Google's 2-for-1 stock split: they are 2.002× the open on average over 560 days. The open, high and low prices are adjusted. The notebook halves those closes.

## Results

Forecasting tomorrow's opening price (test 2016 – Jan 2017):

- Simple forecast (today's price): MAE 7.07, RMSE 9.75
- LSTM (class model): MAE 8.64, RMSE 10.83 (8.02 / 10.36 in another run)

Reference task (same day's close, random 20% test split):

- Reference LSTM: RMSE 7.43 (13.7 in another run; it changes from run to run)
- (High + Low) / 2: RMSE 3.30
- Linear regression (same 4 features): RMSE 2.84
- Reference LSTM on raw (split-affected) data: RMSE 164.6

## Key findings

- The class LSTM does not beat the simple "tomorrow = today" forecast. This is consistent with short-term stock prices behaving close to a random walk.
- The reference solves an easier problem, because the close always lies between the day's high and low. Even so, it errs several times as much as a simple average. The likely causes are that inputs are not scaled, that features are read as time steps, and that the test error is never measured.

## Files

| File | Content |
|---|---|
| `Stock_LSTM.ipynb` | Notebook |
| `Google_Stock_Price_Train.csv`, `Google_Stock_Price_Test.csv` | Data |
| `google_lstm.h5` | Class LSTM model |
| `google_open_scaler.pkl` | MinMaxScaler fitted on the training period |

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn, TensorFlow/Keras, joblib
