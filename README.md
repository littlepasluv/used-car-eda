# Exploratory Data Analysis: Used-Car Listings (India)

EDA of 4,269 used-car listings from 12 Indian cities. The goal is to understand the data and find patterns **before any modelling**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/used-car-eda/blob/main/EDA_used_car_listings.ipynb)

## Dataset
- **File:** `used_car_listings.csv` (13 columns, 4,269 rows). Column meanings are in `data_dictionary.csv`.
- **Source:** VirtualWorks practice dataset (synthetic, modelled on real-world patterns; describes no real person or listing).
- **Licence:** free to use for the VirtualWorks internship and in a portfolio.

## What the notebook does
1. Loads the data with pandas and describes every column: type, meaning, missing values.
2. Flags data-quality problems (duplicates, inconsistent spellings, impossible values) for Task 2.
3. Summary statistics, skewness and value counts.
4. 9 charts (histograms, box plots, bar charts, scatter plots, correlation heatmap). Each has a title, axis labels and a one-line takeaway.
5. 5 insights backed by numbers or charts, and 3 questions for further analysis.

## Key findings
- Age has the strongest link with price (Spearman ρ = −0.74); km driven is weaker (ρ = −0.57) and overlaps with age.
- Median price by body type: Hatchback 2.36 < Sedan 4.00 < MUV 5.28 < SUV 5.83 lakh ₹.
- Automatics are listed higher than manuals within every fuel type.
- The 1st vs 2nd owner price gap largely shrinks when comparing cars of the same age.
- The raw file has 25 duplicate rows, 11 fuel spellings, 38 city spellings and a few impossible prices and km values.

> These are associations. A correlation is not proof of cause.

## How to run
**Colab:** click the badge above, then *Runtime → Run all*. When prompted, upload `used_car_listings.csv`.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook EDA_used_car_listings.ipynb
```
Keep the CSV in the same folder as the notebook.

## Files
| File | Purpose |
|---|---|
| `EDA_used_car_listings.ipynb` | The analysis notebook (outputs included) |
| `used_car_listings.csv` | Dataset |
| `data_dictionary.csv` | Column meanings |
| `requirements.txt` | Python packages |
