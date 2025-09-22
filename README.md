# Time Series Forecast with Statsmodels & Tensorflow

Time Series Forecast with Statsmodels &amp; Tensorflow on Daily Minimum Temperatures in Melbourne Dataset

It is worth notice that the RMSE on validation data in neural netoworks was calculated on reduced number of data point due to the sequence_length parameter. For more accurate RMSE, please look at RMSE in the title of the prediction plot.

All used models/techniques:
- Naive Seasonal Forecasting
- Exponential Smoothing
- SARIMAX
- Prophet
- Neural Networks (SimpleRNN, LSTM, GRU, 1D Conv)

Best model:

On test dataset score (RMSE): 


Required Libraries:
- Tensorflow
- Numpy
- Pandas
- Seaborn
- Prophet
- Matplotlib
- Statsmodels
- Scipy
- Sklearn
