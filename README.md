his notebook focuses on time series analysis using the "exchange_rate.csv" dataset, which contains daily USD to AUD exchange rates. The notebook covers:

Data Exploration and Preprocessing: It begins by loading and exploring the data, checking for missing values and duplicates, and then converting the date column to a datetime index. The data is also resampled to a monthly frequency to better visualize trends.

Stationarity Testing: The Augmented Dickey-Fuller (ADF) test is used to check for stationarity, and differencing is applied to make the data stationary.

Time Series Modeling: An ARIMA (Autoregressive Integrated Moving Average) model is built and fitted to the training data. The notebook also includes diagnostic plots to evaluate the model's performance.
