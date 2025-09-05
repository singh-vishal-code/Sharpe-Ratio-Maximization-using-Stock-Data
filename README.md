# Optimal Portfolio Design via Sharpe Ratio Maximization
This project focuses on portfolio optimization using the Sharpe Ratio, a widely used metric for risk-adjusted returns. By leveraging historical stock price data, we compute returns, risks, and optimize portfolio weights to maximize the Sharpe Ratio.

**Technologies Used**
Python
Pandas – Data handling
NumPy – Numerical computations
Matplotlib / Seaborn – Visualization
yfinance – Fetching stock data
SciPy – Optimization

**Objectives**
Fetch historical stock price data.
Calculate daily returns and expected returns.
Compute covariance matrix for portfolio risk.
Maximize the Sharpe Ratio using optimization techniques.

**Key Steps**
1. Data Collection
  Fetch stock price data using Yahoo Finance API (yfinance).
2. Return Calculation
   Compute daily log returns and expected annualized returns.
3. Portfolio Optimization
   Calculate portfolio return and volatility.
   Define Sharpe Ratio = (Expected Return - Risk-Free Rate) / Volatility.
   Use SciPy’s minimize function to optimize weights.
4. Visualization
   Plot the Efficient Frontier.
   Show the Optimal Portfolio Weights.
