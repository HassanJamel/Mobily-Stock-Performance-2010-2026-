
<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/mobily-stock-performance-2010-2026" target="_blank">
    <img src="Mobiley (Etihad Etisalat Company).png" alt="Mobiley" alt="Mobiley" width="600">
  </a>
</p>
<br>




# Mobiley (Etihad Etisalat Company) - Stock Market Dataset Documentation

## a. Project Documentation Overview
This document serves as the Project Requirements Document (PRD) and Kaggle dataset documentation for the historical stock market dataset of Mobiley (Etihad Etisalat Company), one of the leading telecommunications operators in Saudi Arabia.

## d. SEO-Optimized Project Name and Description
* **Project Name:** Mobiley (Etihad Etisalat) Stock Market Dataset (2010-2026): Comprehensive Historical Financial Data
* **Description:** Dive into over a decade of historical stock market performance for Mobiley (Etihad Etisalat Company), a major player in the Saudi Arabian telecommunications sector. This comprehensive time-series dataset offers daily trading metrics including Open, High, Low, Close, and Volume from March 2010 to January 2026. Perfect for financial analysts, data scientists, and quantitative researchers looking to build predictive models, conduct algorithmic trading simulations, or analyze telecom sector trends within the Saudi Exchange (Tadawul).

## c. Top 5 Tags
1. `Finance`
2. `Telecommunications`
3. `Time Series Analysis`
4. `Stock Market`
5. `Saudi Arabia`

## b. Dataset Columns and Details
The dataset consists of daily trading data with the following columns:
* **Date:** The date of the trading session in `MM/DD/YYYY` format.
* **Close:** The closing price of the stock at the end of the trading day (in Saudi Riyal - SAR).
* **High:** The highest price at which the stock traded during the day.
* **Low:** The lowest price at which the stock traded during the day.
* **Open:** The opening price of the stock at the beginning of the trading day.
* **Volume:** The total number of shares traded during the session, indicating market liquidity and investor interest.

## e. Coverage
* **Industry Coverage:** Telecommunications, Information Technology, and Mobile Services.
* **Market Coverage:** Saudi Exchange (Tadawul) - TASI index.
* **Data Coverage:** Comprehensive daily historical stock prices and trading volumes representing the financial market performance of Mobiley over a 16-year period.

## f. Temporal and Geospatial Scope
* **Start Date:** 03/03/2010
* **End Date:** 01/29/2026
* **Geospatial Scope:** Saudi Arabia (Riyadh - Headquarters of Mobiley and the Saudi Exchange).

## g. Provenance
The fundamental origin of this data is the Saudi Exchange (Tadawul), the sole entity authorized to act as a securities exchange in Saudi Arabia. 
* **Transformations:** The raw financial data collected from the exchange has been aggregated and structured into a clean, standardized tabular CSV format. The dates have been standardized to `MM/DD/YYYY` format, records have been sorted chronologically, and trading anomalies (if any) have been preserved as they occurred in the live market. No synthetic data generation has been applied, ensuring high fidelity to actual market events.

## h. Dataset Collecting Methodology
The data was collected using automated data extraction pipelines targeting daily historical market reports from verified financial data aggregators (such as Yahoo Finance, Investing.com, or Bloomberg) that source their data directly from the Saudi Exchange (Tadawul). The collection methodology involves taking daily snapshots at the market close, verifying the accuracy of the OHLC (Open, High, Low, Close) prices and trading volumes, and compiling these daily records into a continuous time-series dataset spanning multiple years.

## i. Biggest Problems and Challenges
1. **Market Volatility & Corporate Events:** The telecommunications sector is sensitive to regulatory changes, 5G infrastructure rollouts, and competition. Furthermore, Mobiley experienced significant historical volatility (such as the 2014-2015 financial restatement period), creating massive price swings that models must interpret correctly.
2. **Trading Holidays and Missing Data:** Financial datasets inherently possess gaps due to weekends, national holidays (e.g., Eid holidays in Saudi Arabia), and unexpected market closures. This requires interpolation or specialized handling when building continuous time-series forecasting models.
3. **Data Quality and Corporate Adjustments:** Handling corporate actions such as stock splits, capital reductions, and dividend distributions is a major challenge. If the historical pricing is not perfectly adjusted, it can lead to erroneous algorithmic predictions.
4. **Volume Anomalies:** Extreme spikes in trading volume usually correspond to unrecorded variables in this dataset (e.g., earnings reports, news sentiment, changes in leadership). Analyzing these spikes requires cross-referencing with external news sources.
5. **Predictive Modeling Complexity:** Stock prices are notoriously difficult to predict due to their random walk nature and high noise-to-signal ratios, making accurate machine learning predictions highly challenging without the integration of macroeconomic indicators.

## j. Source of this Dataset
* **Correct Source:** The primary and definitive source for this historical stock data is the Saudi Exchange (Tadawul), usually accessed via global financial data aggregators.
* **Link to the Source:** 
  * [Saudi Exchange - Etihad Etisalat Co. (7020)](https://www.saudiexchange.sa/wps/portal/tadawul/home/)
  * [Yahoo Finance - Etihad Etisalat Company (7020.SR)](https://finance.yahoo.com/quote/7020.SR/)

## k. Step-by-Step Problem Development
1. **Define the Business Problem:** The primary objective is to analyze the historical stock performance of Mobiley to evaluate its market volatility, long-term recovery trajectory (especially post-2015), and correlation with the broader Saudi telecommunications sector.
2. **Data Ingestion and Preprocessing:** Load the CSV dataset into an analytical environment (e.g., Python with Pandas). Clean the data by checking for missing values due to market holidays, ensure the `Date` column is converted to a DateTime object, and set it as the index for time-series operations.
3. **Exploratory Data Analysis (EDA):** Visualize the closing price over the 16-year period to identify macro trends, multi-year support/resistance levels, and major market cycles. Analyze the trading volume to identify periods of peak market interest.
4. **Feature Engineering:** Calculate crucial technical indicators such as Moving Averages (e.g., 50-day and 200-day SMA), Relative Strength Index (RSI), Bollinger Bands, and MACD to establish momentum and trend direction.
5. **Volatility and Risk Assessment:** Compute daily percentage returns, rolling standard deviation (historical volatility), and potentially the Value at Risk (VaR) to quantify the investment risk and reward profile associated with the stock over time.
6. **Predictive Modeling:** Split the data chronologically into training and testing sets. Train time-series forecasting models (like ARIMA, Prophet, or LSTM Neural Networks) on the historical OHLC data to attempt to predict future short-term price movements.
7. **Insight Generation and Reporting:** Synthesize the analytical findings into actionable financial insights. Correlate major price movements with historical corporate events and document the risk-adjusted return potential for prospective investors.
