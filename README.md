# large-language-models-for-finance-project-b
A cross-sectional trading strategy leveraging NLP on ~146K Wall Street Journal headlines to generate sentiment-based alpha on S&amp;P 500 stocks (2016-2023). Built for MODULE ECOM217

# Large Language Models for Finance: Project B

## Project Overview
[cite_start]This repository contains our team's submission for **Project B: Cross-Sectional Sentiment Stock Selection**[cite: 1]. [cite_start]The core objective is to match approximately 146,000 Wall Street Journal headlines to S&P 500 firms [cite: 43][cite_start], classify the underlying sentiment of the news using Natural Language Processing (NLP), and aggregate those predictions into a firm-level trading signal[cite: 40, 41]. 

[cite_start]If the sentiment signal successfully captures market overreaction or momentum, the resulting portfolio aims to generate positive alpha against the benchmark[cite: 44].

## Methodology
The pipeline is divided into three main components:

1. [cite_start]**NLP Pipeline (Part A):** - **Baseline Model:** Classifies headlines using a `TF-IDF -> PCA -> Logistic Regression` architecture[cite: 26, 61].
   - [cite_start]**Advanced Model:** Implements FinBERT (Transformer) to capture deeper contextual relationships and improve classification metrics[cite: 63].
2. **Strategy Design (Part B):**
   - [cite_start]Translates sentiment labels into a daily/monthly firm-level signal ($S_{i,t}$)[cite: 41, 75].
   - [cite_start]Includes topic analysis via K-Means clustering to link specific news themes to firm returns[cite: 85, 86].
3. **Evaluation (Part C):**
   - [cite_start]Assesses the portfolio against an equal-weighted S&P 500 benchmark[cite: 45].
   - [cite_start]Reports on financial metrics including Fama-French 3-factor alpha, Sharpe Ratio, Maximum Drawdown, and Calmar Ratio[cite: 89].

## Data Splits & Backtesting
[cite_start]To prevent overfitting and prove true signal viability, the strategy strictly adheres to an out-of-sample testing framework[cite: 103]:
* [cite_start]**Training & Validation:** 2016-01-01 to 2021-12-31 [cite: 103]
* [cite_start]**Out-of-Sample Test:** 2022-01-01 to 2023-12-31 [cite: 103]

## Repository Structure
* `notebooks/`: Contains the Jupyter notebooks for data preprocessing, NLP modeling, and the final backtesting engine.
* [cite_start]`data/`: (Ignored via `.gitignore`) Location for the raw `wsj_headlines_2023.csv` and `sp500_daily_2023.csv` datasets[cite: 48].
* [cite_start]`results/`: Contains output visualizations, including the 7 required NLP graphics and strategy performance charts[cite: 64, 92].

## Team
* Hikari
* Yusuke
* [Your Name]
