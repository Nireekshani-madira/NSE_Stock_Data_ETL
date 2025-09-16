NSE Stock Data ETL Project
Project Overview

This project demonstrates an ETL (Extract, Transform, Load) pipeline for NSE stock data using Python. It extracts historical stock data, cleans and transforms it, calculates daily returns, stores it in a database, and visualizes stock trends and volatility.

The project is designed to showcase data engineering and analytical skills relevant for a Junior Data Engineer role.


Technology Stack:
Python: Data extraction, cleaning, transformation, automation
Libraries: pandas, numpy, yfinance, matplotlib, sqlalchemy
Database: SQLite (nse_stock_data.db)
Visualization: Matplotlib for stock trends and return distributions

Features:
Extracts historical stock data for NSE companies (INFY, TCS, HDFC Bank).
Cleans datasets: removes missing values and duplicates.
Calculates daily returns for each stock.
Stores cleaned data in a SQLite database.

Visualizes:
    -Stock price trends over time
    -Daily returns distribution
Saves cleaned data as CSV files and graphs as PNGs for easy analysis.

Folder Structure:
NSE_Stock_Data_ETL/
├── NSE_Stock_Data_ETL.ipynb      ← Notebook
├── nse_stock_data.db             ← SQLite database
├── data/                         ← Cleaned CSV files
│   ├── INFY.NS_clean.csv
│   ├── TCS.NS_clean.csv
│   └── HDFCBANK.NS_clean.csv
└── visuals/                      ← Graphs / PNG files
    ├── INFY.NS_price_trend.png
    ├── INFY.NS_daily_returns.png
    ├── TCS.NS_price_trend.png
    ├── TCS.NS_daily_returns.png
    ├── HDFCBANK.NS_price_trend.png
    └── HDFCBANK.NS_daily_returns.png

How to Run:
1.Clone the repository:
    git clone 
2.Open the notebook NSE_Stock_Data_ETL.ipynb in Google Colab or locally.
3.Install required libraries if running locally:
     pip install pandas numpy yfinance matplotlib sqlalchemy
4.Run the notebook to:
     Extract NSE stock data
     Clean and transform data
     Store data in SQLite
     Generate graphs and CSVs

Learning Outcomes:
      -Built an end-to-end ETL pipeline for financial data.
      -Hands-on experience with Python data libraries (pandas, numpy). 
      -Database integration using SQLite.
      -Automated data cleaning and visualization.
      -Learned to analyze stock trends and volatility.

        








    
