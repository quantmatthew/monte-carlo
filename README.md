### Overview
A stochastic process for stock price predictions in Python 3.14.0
### Installations
In the terminal, enter the following:
```
pip install pandas
```
```
pip install numpy
```
```
pip install matplotlib
```

### Stock Data (Dataframe)
Stock data can be obtained from the NASDAQ website and must be exported as a CSV file.
**Place the CSV and the 'Monte Carlo' Python script in the same folder.**
```
dataframe = pd.read_csv('filename.csv', parse_dates=True, index_col='Date')'
```
To show dataframe:
```
dataframe
```
Output:
```
            Open	High	Low	    Close	Volume
Date					
2026-03-16	152.45	153.86	151.17	152.72	32,898,949
2026-03-13	153.30	154.56	148.58	150.95	42,460,566
2026-03-12	153.01	155.88	150.98	153.50	54,409,801
2026-03-11	151.38	153.17	149.33	151.60	33,955,898
2026-03-10	155.99	156.66	150.14	151.14	47,501,391
2026-03-09	155.69	158.44	152.97	156.43	47,574,199
2026-03-06	150.44	161.45	150.29	157.16	74,980,867
2026-03-05	152.94	156.38	149.61	152.67	50,714,512
2026-03-04	148.43	154.52	148.06	153.19	60,062,168
2026-03-03	142.10	147.50	138.20	147.22	67,460,195
2026-03-02	140.78	147.14	140.52	145.17	72,683,883
2026-02-27	134.07	138.10	133.98	137.19	59,412,398
2026-02-26	133.85	137.51	132.63	135.94	45,100,008
2026-02-25	130.61	136.09	129.18	134.19	53,078,289
2026-02-24	129.01	130.24	126.37	128.84	47,121,441
2026-02-23	132.04	132.04	127.39	130.60	52,512,160
2026-02-20	132.37	136.21	131.17	135.24	53,726,809
2026-02-19	132.31	136.16	131.01	134.89	42,197,238
2026-02-18	135.89	140.96	134.87	135.38	59,677,078
2026-02-17	128.90	134.32	127.29	133.02	48,407,141
```
### Simulate Future Walks
Simulation parameters
```
num_simulations = 252
forecast_days = 252
```
Initialize the simulation array
```
simulations = np.zeros((num_simulations, forecast_days))
```
Last closing price
```
last_price = dataframe['Close'].iloc[-1]
```
Daily returns
```
daily_returns = dataframe['Close'].pct_change().dropna()
```

### Generate Future Walks
**A loop will be used to plot the 252 simulations/walks**
Loop through all possible numbers of walks
```
for i in range(num_simulations):
```
Using NumPy, generate random daily returns for the total forecast days
```
cumulative_returns = np.random.choice(daily_returns, size=forecast_days, replace=True).cumsum()
```
Simulations with their cumulative returns
```
simulations[i, :] = last_price * (1 + cumulative_returns)

print(simulations)
```

### Plot Results
The title can be customized based on the security being analyzed. In this case, it is Palantir (PLTR)
```
plt.figure(figsize=(10,6))
for i in range(num_simulations):
    plt.plot(simulations[i], alpha=0.5)
plt.title('Monte Carlo Simulation of PLTR')
plt.xlabel('Days')
plt.ylabel('Price ($)')
plt.show()
```

### Output
<img width="862" height="547" alt="image" src="https://github.com/user-attachments/assets/009e5b03-05ee-4d63-ab25-e67306438a91" />
