# Portfolio-Optimization-Risk-Management
Equity portfolio optimization (Markowitz, CML) and quantitative risk management (Historical VaR/TVaR) modeled in Excel for U.S. Mega-Cap Tech stocks.

# 📈 Investment Portfolio Optimization & Quantitative Risk Management

## 📌 Executive Summary
This project presents an end-to-end quantitative financial analysis and portfolio optimization framework built in **Microsoft Excel**. Using historical daily price data (+2,200 observations per asset), the model constructs and evaluates optimal equity portfolios composed of U.S. Mega-Cap Tech stocks (**NVIDIA, Amazon, Netflix, Adobe, AMD**) benchmarked against the **NASDAQ Composite Index** and a **Risk-Free Rate**.

---

## 🛠️ Methodologies & Financial Models Applied

### 1. Modern Portfolio Theory (MPT) & CML
- **Variance-Covariance Matrix Construction:** Modeled inter-asset correlations to measure portfolio variance.
- **Markowitz Efficient Frontier:** Calculated optimal weights for Long-only vs. Long/Short strategies.
- **Capital Market Line (CML):** Integrated the risk-free asset to identify the optimal Tangency Portfolio maximizing the Sharpe Ratio.

### 2. Capital Asset Pricing Model (CAPM) & Performance Attribution
- **Beta Estimation:** Measured individual asset and portfolio systematic risk against the market index ($NASDAQ$).
- **Security Market Line (SML):** Evaluated risk-adjusted expected returns vs. actual performance.
- **Risk/Return Metrics:** Calculated **Sharpe Ratio, Treynor Ratio, Jensen's Alpha, Tracking Error, and Information Ratio**.

### 3. Quantitative Risk Management (VaR & TVaR)
- **Historical Simulation:** Analyzed severe market movements using over 2,200 daily records.
- **Value at Risk (VaR 99%):** Quantified maximum expected losses at a 99% confidence interval over a 1-year horizon.
- **Tail VaR / Expected Shortfall (TVaR):** Evaluated extreme downside tail-risk exposure during stress periods.

---

## 📁 Repository Structure
- `Portfolio-Optimization-Risk-Management.xlsx`: Interactive Excel workbook containing raw financial data, return/risk calculations, covariance matrices, CAPM regressions, and VaR simulations.

---

## 👨‍💻 Author
- **Miguel Marcano** – Business Analytics & Business Administration Student
