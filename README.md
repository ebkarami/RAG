# RAG-Based Semiconductor Stock Price Prediction

This repository contains Jupyter notebooks exploring the use of **Retrieval-Augmented Generation (RAG)** for semiconductor stock price prediction.

The approach combines multiple information sources, including:
- Historical stock prices
- Company earnings reports
- Financial news articles
- Market and investor sentiment

The project focuses on the **top 10 semiconductor stocks listed on Nasdaq**, using financial and textual data to support stock price analysis and prediction.

## Versions

### V1 – Initial Implementation
The initial implementation included a `load_news` function for retrieving financial news. However, this function was extremely slow, so it was temporarily commented out.

With news retrieval disabled, the notebook runs in less than 15 minutes.

### V2 – Optimized News Retrieval
The `load_news` function was optimized using **Google News RSS**, which:
- Does not require an API key.
- Supports date-range-based queries.
- Returns approximately 100 articles per query, at most.

To improve news coverage, the implementation performs approximately one query per company per month, resulting in roughly 400 requests for the full dataset.

The estimated execution time is **15–25 minutes**, depending on Google News response times and potential request throttling.
