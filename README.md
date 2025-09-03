Trading Signal Generation using MACD and RSI indicators
=======================================================

This project provides a Python script for generating trading signals for the NIFTY 50 index (^NSEI) based on the Moving Average Convergence Divergence (MACD) and Relative Strength Index (RSI) indicators.

Description
-----------

The script, implemented in a Jupyter Notebook, downloads historical stock data for the NIFTY 50 index from Yahoo Finance for a specified period (January 1, 2023, to January 1, 2024). It then calculates the MACD and RSI indicators and uses a combination of these indicators to generate buy and sell signals. Finally, it visualizes the stock price, MACD, and RSI with the generated signals using Matplotlib.

Features
--------

*   **Historical Data:** Downloads historical stock data for the NIFTY 50 index.
    
*   **MACD Calculation:** Calculates the 12-day EMA, 26-day EMA, MACD line, and signal line.
    
*   **RSI Calculation:** Calculates the 14-day RSI.
    
*   **Signal Generation:**
    
    *   **Buy Signal:** Generated when the MACD is below the signal line and the RSI is below 30 (oversold).
        
    *   **Sell Signal:** Generated when the MACD is above the signal line and the RSI is above 70 (overbought).
        
*   **Visualization:** Plots the stock's closing price, buy/sell signals, MACD with its signal line, and the RSI with overbought/oversold levels.
    

Requirements
------------

*   pandas
    
*   numpy
    
*   yfinance
    
*   matplotlib
    

Installation
------------

1.  Bashgit clone https://github.com/your-username/Trading\_Signal\_Generation\_using\_MACD\_and\_RSI\_indicators.git
    
2.  Bashpip install pandas numpy yfinance matplotlib
    

Usage
-----

1.  Open the code.ipynb file in a Jupyter Notebook environment.
    
2.  Run the code cells to download the data, calculate the indicators, generate signals, and plot the results.
    
3.  The output will be a series of plots visualizing the stock price with buy and sell signals, the MACD indicator, and the RSI indicator.