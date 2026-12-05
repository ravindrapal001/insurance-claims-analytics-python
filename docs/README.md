# Insurance Claims Analytics Using Python

## Project Overview

This project focuses on **Exploratory Data Analysis (EDA), Data Cleaning, Data Visualization, and Statistical Hypothesis Testing** using Python to analyze insurance claims data.

The objective is to explore customer and insurance claims information, identify meaningful patterns and trends, investigate factors associated with claim amounts and fraudulent claims, and derive data-driven business insights.

The analysis follows an end-to-end data analytics workflow using Python and its major data analysis libraries.

## Project Objectives

- Understand and explore insurance claims and customer datasets.
- Perform data quality assessment and data cleaning.
- Identify and handle missing values, duplicate records, and inconsistent data types.
- Integrate customer and claims information for analysis.
- Perform feature engineering and customer age categorization.
- Analyze claim amounts across customer segments, gender, age groups, and incident causes.
- Investigate fraudulent and non-fraudulent claims.
- Perform exploratory data analysis and statistical visualizations.
- Apply hypothesis testing to investigate relationships and differences in insurance claims.
- Translate analytical findings into meaningful business insights.

## Dataset Information

The case study refers to two datasets:

| Dataset | Description |
|---|---|
| `claims_data.csv` | Insurance claims-related information |
| `cust_data.csv` | Customer-related information |

**Note:** The original datasets are not included in this public repository unless redistribution permission is available.

## Project Workflow

### 1. Data Loading and Understanding
- Import datasets using Pandas.
- Examine dataset dimensions, columns, and structure.
- Inspect data types and identify inconsistencies.

### 2. Data Cleaning and Preprocessing
- Handle missing values.
- Identify and investigate duplicate records.
- Correct data types and inconsistent values.
- Convert claim amounts into numerical format.
- Prepare datasets for further analysis.

### 3. Feature Engineering
- Calculate customer age.
- Categorize customers into age groups.
- Create additional analytical features where required.
- Prepare data for customer and claims analysis.

### 4. Exploratory Data Analysis (EDA)
- Analyze claim amounts and their distributions.
- Examine claims by customer segment and gender.
- Investigate incident causes and fraudulent claims.
- Explore monthly claim trends.
- Identify patterns across customer demographics.

### 5. Data Visualization
Create meaningful visualizations using Matplotlib and Seaborn to communicate analytical findings.

### 6. Statistical Hypothesis Testing
Apply appropriate statistical methods to investigate business questions, including:

- Comparison of claim amounts between male and female customers.
- Relationship between age categories and customer segments.
- Comparison of claim amounts across different age groups.
- Investigation of claim amount benchmarks.
- Relationship between policy claims and claim amounts.

### 7. Business Insights
Interpret statistical and analytical findings and document their potential business implications.

## Tools and Technologies

| Category | Tools |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook, VS Code |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels |
| Version Control | Git, GitHub |

## Repository Structure

```text
insurance-claims-analytics-python/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│       └── README.md
│
├── notebooks/
│   ├── README.md
│   └── insurance_claims_analysis.ipynb
│
├── outputs/
│   ├── figures/
│   │   └── README.md
│   └── reports/
│       └── README.md
│
├── docs/
│
├── .gitignore
├── LICENSE
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/ravindrapal001/insurance-claims-analytics-python.git
```

2. Navigate to the project directory:

```bash
cd insurance-claims-analytics-python
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

4. Obtain the datasets from an authorized source and place them in the `data/raw/` directory.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `notebooks/insurance_claims_analysis.ipynb` and execute the analysis.

## Project Status

**Status: In Progress**

The project is being developed incrementally. Data preparation, exploratory analysis, visualization, statistical testing, and documentation will be updated as the analysis progresses.

## Author

**Ravindra Pal**

- GitHub: [ravindrapal001](https://github.com/ravindrapal001)
- LinkedIn: [Ravindra Pal](https://www.linkedin.com/in/ravindrapal01)

---

*This project is developed for practical learning and portfolio demonstration in Python-based Data Analytics.*
