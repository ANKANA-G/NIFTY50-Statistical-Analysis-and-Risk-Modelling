# NIFTY 50 Stock Market Analysis | Statistical Modelling & Risk Assessment

This project presents a comprehensive statistical and probabilistic analysis of the NIFTY 50 index using Python, based on 1,660 trading-day observations from February 2020 to October 2026.

The analysis integrates exploratory data analysis, probability distribution fitting, statistical hypothesis testing, multivariate analysis, financial risk assessment, technical indicators, machine learning, and Monte Carlo simulation to investigate market behaviour, return distributions, volatility, and forecasting uncertainty.

• Key Components:

• Exploratory Data Analysis: Analyzed price movements, trading volume, return distributions, correlations, and outliers.

• Probability Modelling: Evaluated seven probability distributions, identifying Student's t-distribution as the best fit for daily returns.

• Statistical Inference: Applied normality tests, t-tests, chi-square tests, correlation analysis, ANOVA, and confidence intervals.

• Multivariate Analysis: Implemented multiple linear regression, PCA, factor analysis, and multicollinearity diagnostics.

• Financial Risk Assessment: Estimated volatility, Sharpe ratio, Value at Risk (VaR), Conditional VaR, maximum drawdown, and tail risk.

• Technical Analysis & Back testing: Evaluated RSI, MACD, and moving-average strategies against a buy-and-hold benchmark.

• Machine Learning: Explored Random Forest, Logistic Regression, Gradient Boosting, neural networks, and LSTM, with attention to data leakage and model validation.

• Monte Carlo Simulation: Generated 20,000 simulated market paths to estimate future index ranges and associated probabilities.

• Key Findings:

• NIFTY 50 daily returns exhibit significant non-normality and heavy tails.

• Student's t-distribution provides a better fit than the Normal distribution.

• Normal-based risk estimates underestimate extreme market losses.

• PCA's first two components explain approximately 75.4% of the total variance.

• Forward-looking machine-learning models achieved approximately 49–51% accuracy, highlighting the difficulty of predicting daily market direction.

• Monte Carlo simulation provides probability-based forecasts rather than relying on a single predicted index value.


• Tools & Technologies: 
Python, Google Collab, Pandas, NumPy, SciPy, Statsmodels, Scikit-learn, Matplotlib, Seaborn, ML.

The project demonstrates the application of statistical inference, probability theory, financial analytics, and predictive modelling to real-world market data, with an emphasis on interpreting uncertainty and evaluating model limitations.
