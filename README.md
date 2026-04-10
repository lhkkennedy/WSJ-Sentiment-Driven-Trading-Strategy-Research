# large-language-models-for-finance-project-b
A cross-sectional trading strategy leveraging NLP on ~146K Wall Street Journal headlines to generate sentiment-based alpha on S&amp;P 500 stocks (2016-2023). Built for MODULE ECOM217

# Large Language Models for Finance: Project B

## Project Overview
This repository contains our team's submission for Project B: Cross-Sectional Sentiment Stock Selection. We map ~146,000 Wall Street Journal headlines to S&P 500 firms, classify sentiment using NLP, and aggregate predictions into a firm-level trading signal to generate alpha.

## Methodology
1. **NLP Pipeline (Part A):** Baseline (TF-IDF -> PCA -> Logistic Regression) and Advanced (FinBERT).
2. **Strategy Design (Part B):** Daily/monthly sentiment signal ($S_{i,t}$) and K-Means topic analysis.
3. **Evaluation (Part C):** Portfolio backtesting against an equal-weighted benchmark (Fama-French alpha, Sharpe, Max Drawdown).

## Backtesting Framework
* **Train/Validate:** 2016-01-01 to 2021-12-31
* **Out-of-Sample Test:** 2022-01-01 to 2023-12-31

## Repository Structure
* `notebooks/`: Jupyter notebooks for data processing, NLP modeling, and backtesting. *ALSO CONTAINS THE INPUTS REQUIRED TO RUN THEM*
* `data/`: Raw WSJ and S&P 500 datasets.
* `results/`: Visualization outputs and performance charts.

## Team
* Kirubel
* Hikari
* Yusuke
* James
* Bianca
* Morgan
* Arjun
