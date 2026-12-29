# How Has Inflation Changed in Egypt?

An exploratory economics and Python data analysis project examining Egypt's annual consumer price inflation from **1960 to 2025** using official World Bank data.

## Key Findings

| Metric | Value |
| :--- | :--- |
| **Coverage** | 1960–2025 (66 annual observations) |
| **Highest Inflation Year** | 2023 (**33.88%**) |
| **Lowest Inflation Year** | 1962 (**-3.00%**) |
| **Historical Average (1960–2025)** | **10.40%** |

## Project Structure

```text
egypt-inflation-analysis/
├── data/
│   └── egypt_inflation_worldbank.csv    # Clean annual inflation series (1960–2025)
├── notebooks/
│   └── egypt_inflation_analysis.ipynb   # Analysis, visualization, and economic summary
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run

### Option 1: Google Colab (No setup required)
1. Open [Google Colab](https://colab.research.google.com/).
2. Click **File → Upload notebook** and select `notebooks/egypt_inflation_analysis.ipynb`.
3. Click **Runtime → Run all**.

### Option 2: Local / PyCharm
1. Open this folder in PyCharm (or your terminal) and activate a Python virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `notebooks/egypt_inflation_analysis.ipynb` and run all cells (or launch `jupyter notebook` from the terminal).

## Data Source
- **World Bank Open Data:** Indicator `FP.CPI.TOTL.ZG` (*Inflation, consumer prices (annual %)*) for Egypt, Arab Rep. (`EGY`).
