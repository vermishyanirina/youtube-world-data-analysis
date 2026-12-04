# youtube-world-data-analysis
Exploratory data analysis of global YouTube statistics and country-level indicators using Python, Pandas, NumPy and Matplotlib.

# YouTube & World Data Analysis

## Project Overview

This project explores global YouTube statistics and investigates how YouTube channel performance relates to country-level indicators.

Using Python, I performed exploratory data analysis (EDA) to identify patterns in channel popularity, subscriber counts, content categories, and geographical distribution.

The project combines two datasets to explore the relationship between YouTube statistics and broader country-level characteristics.

## Objectives

- Explore the distribution of YouTube channels across different categories.
- Identify the most popular YouTube channels based on subscriber counts.
- Examine the geographical distribution of YouTube statistics.
- Combine YouTube data with country-level indicators.
- Investigate whether factors such as urban population and upload activity show relationships with channel popularity.

## Datasets

The analysis uses two datasets:

1. **Global YouTube Statistics** – information about YouTube channels, including subscribers, video views, uploads, categories, and countries.
2. **World Data 2023** – country-level indicators, including demographic and socio-economic information.

The datasets are not included in this repository. Please refer to their original sources and add the CSV files to the `data/` folder before running the notebook.

## Technologies & Libraries

- Python
- Pandas – data manipulation and cleaning
- NumPy – numerical operations
- Matplotlib – data visualization
- Google Colab / Jupyter Notebook

## Project Structure

```text
youtube-world-data-analysis/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── youtube_world_data_analysis.ipynb
│
└── data/
    └── README.md
```

## Methodology

The project follows several stages:

1. **Data loading and inspection** – examining dataset structure, dimensions, data types, and missing values.
2. **Data cleaning** – handling inconsistent country names, converting numerical columns, and preparing the datasets for analysis.
3. **Exploratory data analysis** – examining subscriber counts, channel categories, and geographical patterns.
4. **Data integration** – combining YouTube statistics with country-level indicators.
5. **Visualization and interpretation** – using charts to identify patterns and discuss possible relationships.

## Key Findings

The analysis explores several observations:

- T-Series appears among the leading channels by subscriber count.
- The United States and India are prominent in the geographical distribution of channels.
- Entertainment and music are important content categories.
- A higher number of uploads does not necessarily correspond to a higher subscriber count.
- The relationship between urban population and YouTube channel popularity does not appear particularly strong in the exploratory analysis.

These observations are descriptive and should not be interpreted as evidence of causation.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Place the original CSV datasets inside the `data/` directory.
4. Open the notebook in Jupyter Notebook or Google Colab.
5. Run the cells in order.

## Purpose

This project was developed to practice data analysis, data cleaning, visualization, and working with multiple datasets. It also explores how data can be used to investigate patterns connecting digital platforms with real-world characteristics.

