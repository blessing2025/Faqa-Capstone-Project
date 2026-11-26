# Global Health & Well-being and Human Development Analysis
An exploratory data analysis (EDA) and statistical modeling project examining global trends, regional disparities, and key socioeconomic drivers across Health & Well-being, Education, and Human Development indicators (2012–2021).
Project Overview
Understanding how economic growth, health outcomes, and human development interact is essential for evaluating global progress. Using country-level panel data across 188 countries, this project:
Cleans and standardizes multi-year health, demographic, and economic indicators.
Compares global performance between the baseline year (2012) and the latest available year (2021).
Identifies top-performing nations and the biggest improvers in GDP_Per_Capita and Life_Expectancy.
Evaluates statistical relationships and linear trends across development indicators.
Repository Structure
global-health-edu-hdi-analysis/
├── data/
│   ├── global_health.csv                        # Original Kaggle dataset (2012–2021)
│   └── cleaned_global_health_development.csv  # Cleaned dataset after interpolation & imputation
├── reports/
│   ├── summary_start_vs_end.csv               # 2012 vs. 2021 descriptive statistics
│   ├── country_changes_start_to_end.csv       # Country-level net changes (2012–2021)
│   └── education_vs_development.png           # Regression & correlation visualization
├── global_health.ipynb              # analysis
└── README.md                                  # Project documentation


# Dataset
Source: Global Health and Development (2012–2021) on Kaggle
Coverage: 188 countries from 2012 to 2021
Key Variables Analyzed:
Life_Expectancy — Average life expectancy at birth (years)
GDP_Per_Capita — Gross Domestic Product per capita
Total_Population & additional demographic/health indicators
Note: To run the notebooks locally, download the CSV from Kaggle and place it inside the data/ directory.
Setup & Installation
Clone the repository:
git clone https://github.com/<your-username>/global-health-edu-hdi-analysis.git
cd global-health-edu-hdi-analysis


Create and activate a virtual environment:
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate


Install dependencies:
pip install --upgrade pip
pip install jupyterlab notebook pandas numpy matplotlib seaborn scipy


Launch Jupyter:
jupyter lab


# Methodology & Workflow
Data Inspection & Cleaning:
Audited schema, data types, and missing value distributions across all columns.
Applied country-level linear interpolation with forward/backward filling and median fallback for missing numeric observations.
Exploratory Data Analysis (EDA):
Computed descriptive statistics (mean, median, std) comparing 2012 and 2021.
Ranked top-performing countries and calculated net decade improvements.
Statistical Analysis & Visualization:
Generated correlation heatmaps and ordinary least squares (OLS) regression plots (R, R², and p-value) to quantify relationships between economic output and health outcomes.
# Tools & Libraries
Language: Python 3
Environment: JupyterLab / Jupyter Notebook
Data Manipulation: pandas, numpy
Visualization: matplotlib, seaborn
Statistical Testing: scipy
# Future Improvements
Merge external Education indicators (e.g., Mean Years of Schooling and Literacy Rate from Our World in Data / UNDP HDR) for deeper multi-dimensional HDI modeling.
Build an interactive dashboard (Streamlit or Plotly Dash) to filter trends by region and income tier.
License
This project is open-source and available under the MIT License.
