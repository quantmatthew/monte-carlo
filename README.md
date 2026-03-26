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
