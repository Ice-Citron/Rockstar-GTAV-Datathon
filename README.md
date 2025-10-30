# Rockstar GTA V Datathon 2025

This repository contains the code and analysis for my participation in the Rockstar Inc. Datathon held on **28 October 2025**.

## Overview

This project analyzes Grand Theft Auto V (GTA V) player data to uncover insights into player behavior, spending patterns, and activity trends. The analysis focuses on data integration, missing value investigation, and pattern discovery across multiple datasets.

## Dataset

The analysis uses three primary datasets:
- **player_statistics.csv** - Player performance metrics and statistics
- **item_spend.csv** - In-game purchase transactions and spending data
- **player_activity.csv** - Player engagement and activity logs

## Analysis Components

### 1. Data Integration and Preprocessing
- Merging multiple datasets based on account_id, platform_id, and occur_date
- Duplicate detection and handling
- Missing value analysis and treatment
- Date standardization and data type conversions

### 2. Spending Pattern Analysis
- Aggregation of daily spending per player
- Item purchase frequency and distribution
- Spending behavior across different player segments

### 3. Principal Component Analysis (PCA)
- Dimensionality reduction for pattern discovery
- Comparative analysis between missing and non-missing data subsets
- Feature importance identification

### 4. Missing Data Investigation
- Systematic analysis of missing values in item_spend data
- Pattern identification in data completeness
- Impact assessment of missing data on overall analysis

## Repository Structure

```
Rockstar-GTAV-Datathon/
├── Rockstar_Datathon.ipynb    # Main analysis notebook
└── README.md                   # Project documentation
```

## Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib/seaborn** - Data visualization (assumed based on typical datathon workflows)
- **scikit-learn** - Machine learning and PCA analysis

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Running the Analysis

1. Clone this repository
2. Ensure the required CSV files are in the same directory as the notebook
3. Open the Jupyter notebook:
   ```bash
   jupyter notebook Rockstar_Datathon.ipynb
   ```
4. Run all cells sequentially

## Key Findings

The analysis explores:
- Patterns in player engagement and retention
- Correlation between activity levels and spending behavior
- Distribution of missing values and their potential significance
- Principal components driving player behavior variance

## Author

Submitted for the Rockstar Inc. Datathon - 28 October 2025

## Acknowledgments

Thanks to Rockstar Inc. for organizing this datathon and providing the dataset for analysis.
