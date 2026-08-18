# S&P 500 Market Analysis

## Overview

This project explores historical market data from companies in the S&P 500 to identify patterns, relationships, and correlations within the data. The goal is to develop a better understanding of financial market data through exploratory data analysis, data cleaning, visualization, statistical analysis, and eventually machine learning.

Rather than beginning with a predetermined predictive model, this project follows a data-driven approach. I am first exploring the data, documenting observations, asking questions, and determining which analytical and machine learning techniques are appropriate based on the patterns discovered.

## Project Goals

- Explore historical S&P 500 market data
- Identify patterns and relationships between financial variables
- Analyze correlations between companies and financial metrics
- Practice data cleaning and preprocessing
- Develop meaningful visualizations
- Document data-related decisions and observations
- Determine which statistical or machine learning methods are appropriate for the data
- Eventually store and analyze the data using SQL
- Explore the potential use of deep learning for financial time-series analysis

## Data Collection

The financial data is collected using the `yfinance` Python library, which provides access to historical market data from Yahoo Finance.

The initial dataset is based on an S&P 500 company list. For this project, I selected the first 50 companies from the list for analysis.

### Data Selection

The decision to analyze the first 50 companies was made to create a manageable subset of the S&P 500 while still working with real-world financial data.

During the initial exploration, I noticed that some companies contained fewer historical observations than others.

After investigating this difference, I found that companies with fewer observations generally had shorter available trading histories. Rather than modifying or excluding these companies simply to make the datasets uniform, I decided to retain the data.

This decision reflects the purpose of the project: to analyze the selected companies as they actually exist in the dataset rather than artificially changing the data for convenience.

## Data Cleaning

Data cleaning is being performed as the dataset is explored.

One issue identified during the initial analysis involved date formatting and alignment. When examining the data across multiple companies, dates were not initially being interpreted consistently, which affected how the datasets could be compared.

The data was cleaned and the date information was corrected to ensure that observations could be properly organized and analyzed over time.

Additional cleaning decisions will be documented as the project develops.

## Current Analysis

The analysis is currently being performed incrementally, beginning with individual companies before expanding to comparisons across multiple companies.

### NVIDIA

The first company being examined in detail is NVIDIA (`NVDA`).

The current analysis focuses on understanding the structure and contents of the NVIDIA dataset before applying more advanced techniques.

Areas being explored include:

- Historical price data
- Trading volume
- Daily changes
- Relationships between financial variables
- Correlations
- Distribution of values
- Trends over time
- Potential outliers
- Missing or inconsistent data

The purpose of analyzing NVIDIA first is to understand the data and establish an analytical process before applying the same approach to the remaining companies.

## Research Questions

Questions being explored throughout the project include:

1. What patterns exist within historical S&P 500 market data?
2. Which financial variables are strongly correlated?
3. Do different S&P 500 companies exhibit similar patterns in their market behavior?
4. How does trading volume relate to price movements?
5. Are there noticeable trends or unusual observations within individual companies?
6. Can companies be grouped based on similarities in their historical market behavior?
7. Which variables are most useful for explaining or predicting market behavior?
8. What statistical or machine learning methods are appropriate for this type of data?

These questions may change as new patterns and observations are discovered.

## Exploratory Data Analysis

Exploratory data analysis will be used to understand the structure and behavior of the dataset before applying machine learning models.

Planned analysis includes:

- Summary statistics
- Correlation analysis
- Distribution analysis
- Time-series visualizations
- Price movement analysis
- Trading volume analysis
- Comparison between companies
- Identification of potential outliers
- Relationship analysis between variables

Visualizations will be added throughout the project to help identify patterns that may not be immediately apparent from the raw data.

## Machine Learning

Machine learning will be considered after the exploratory analysis is completed.

The specific modeling approach has not yet been determined. Since the project contains primarily numerical and time-series data, possible approaches may include:

- Regression
- Classification
- Clustering
- Time-series modeling
- Dimensionality reduction
- Deep learning

The final modeling approach will be determined based on the patterns and research questions identified during exploratory analysis.

## Future Work

Potential future developments include:

- Expand analysis from the first 50 companies to a larger portion of the S&P 500
- Store the collected data in SQL
- Perform cross-company correlation analysis
- Develop additional visualizations
- Engineer additional financial features
- Experiment with machine learning models
- Explore time-series prediction
- Investigate deep learning approaches
- Compare traditional machine learning with deep learning approaches

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yfinance
- SQL / MySQL or Microsoft SQL Server
- Scikit-learn
- Deep Learning frameworks (future)

## Project Status

**Status: In Progress**

This project is actively being developed. Analysis, observations, data-cleaning decisions, and research questions will be updated as the project progresses.

## Repository Structure

SP500-Market-Analysis/
│
├── SP500_data/
├── SP500_analysis.py
├── README.txt