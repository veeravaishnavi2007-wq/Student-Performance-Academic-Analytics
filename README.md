# Student Performance Analysis – Exploratory Data Analysis (EDA)

## 1. Project Overview
This project performs Exploratory Data Analysis (EDA) on the UCI Student Performance dataset. It focuses on the Mathematics course file, `student-mat.csv`, and explores how student, family, school and study-related attributes are associated with academic grades.

The main outcome examined is `G3`, the final Mathematics grade, measured on a scale from 0 to 20.

## 2. Objectives
- Understand the structure and characteristics of the dataset.
- Check the dataset for missing values and duplicate records.
- Examine the distributions of the first-period, second-period and final grades (`G1`, `G2`, `G3`).
- Explore grade differences across study-time categories, sex, school and absence groups.
- Examine correlations between numerical variables and the final grade.
- Identify potential outliers using the Interquartile Range (IQR) method.
- Present findings through tables and visualizations.

## 3. Dataset Information
- **Dataset name:** Student Performance
- **Source:** UCI Machine Learning Repository
- **Official URL:** https://archive.ics.uci.edu/dataset/320/student+performance
- **File analyzed:** `student-mat.csv` (Mathematics course)
- **Rows and columns in the submitted notebook:** 395 rows × 33 columns
- **Target/outcome variable:** `G3`
- **Grade scale:** 0–20
- **Delimiter:** Semicolon (`;`)

The UCI collection also contains a Portuguese-language course file. This project focuses on the Mathematics file only.

### Download and placement
Download `student-mat.csv` from the official UCI page and place it in:

```text
data/raw/student-mat.csv
```

The raw dataset is not bundled with this project. Use the official UCI source rather than an unofficial copy.

## 4. Tools and Technologies
- **Python** – programming language
- **Pandas** – data loading, cleaning and analysis
- **NumPy** – numerical operations
- **Matplotlib** – plotting
- **Seaborn** – statistical visualizations
- **Jupyter Notebook** – interactive analysis environment

## 5. Analysis Workflow
1. Load the Mathematics CSV file.
2. Inspect rows, columns, data types and descriptive statistics.
3. Check missing values and duplicate records.
4. Separate numerical and categorical variables.
5. Analyze grade distributions using descriptive statistics and plots.
6. Compare final grades across selected student groups.
7. Examine numerical correlations using a correlation matrix and heatmap.
8. Screen selected variables for potential outliers using IQR.
9. Summarize findings and recommendations.

## 6. Key Findings from the Submitted Notebook
The executed output in the submitted notebook reports:

- Dataset size: **395 records and 33 columns**
- Missing values: **0**
- Duplicate records: **0**
- Mean `G1`: **10.91**
- Mean `G2`: **10.71**
- Mean `G3`: **10.42**
- Correlation of `G3` with `G2`: **0.905**
- Correlation of `G3` with `G1`: **0.801**
- Correlation of `G3` with `failures`: **−0.360**
- Correlation of `G3` with `studytime`: **0.098**

Mean final grade by study-time category:
- Category 1: 10.05
- Category 2: 10.17
- Category 3: 11.40
- Category 4: 11.26

These are descriptive results from this dataset. They do not establish that a factor causes a change in student grades.

## 7. Project Structure
```text
Student_Performance_EDA/
├── README.md
├── requirements.txt
├── data/
│   ├── README.md
│   ├── raw/
│   │   └── student-mat.csv       # Download separately from UCI
│   └── processed/
├── notebooks/
│   └── student_performance_eda.ipynb
├── reports/
│   └── EDA_Findings_Report.docx
├── presentation/
│   └── Student_Performance_EDA.pptx
└── visualizations/
```

## 8. How to Run the Project
1. Install Python 3.
2. Download the dataset and place `student-mat.csv` in `data/raw/`.
3. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open the notebook:

```bash
jupyter notebook notebooks/student_performance_eda.ipynb
```

5. Run the notebook cells from top to bottom.

## 9. Limitations
- The analysis is based on a historical dataset from two Portuguese secondary schools and may not represent other schools or current student populations.
- The analysis is observational; correlation does not imply causation.
- `G1` and `G2` are earlier grades and are strongly related to `G3`. They would not be suitable as predictors for an early intervention made before those assessments are available.
- IQR outlier flags indicate values for review; they do not automatically mean that records are incorrect.
- This project is an EDA study and does not claim to be a validated prediction or student-ranking system.

## 10. Reference
Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository.  
https://archive.ics.uci.edu/dataset/320/student+performance
