# Cars – Exploratory Data Analysis

**Student:** Sanket Parikh  
**Course:** Artificial Intelligence and Machine Learning  
**Batch:** December–February  
**Project:** Minor project

## Overview
This project performs exploratory data analysis (EDA) on the UCI Automobile dataset (1985). It inspects the dataset, handles missing values and duplicate records, calculates descriptive statistics, flags potential outliers, and explores patterns in vehicle prices and specifications.

## Dataset
- **Name:** Automobile (1985)
- **Source:** UCI Machine Learning Repository
- **Records:** 205 (before cleaning)
- **Features:** 25
- **Reference:** Schlimmer, J. (1985), https://doi.org/10.24432/C5B01C
- The notebook retrieves the dataset using the `ucimlrepo` Python package. The raw dataset is not duplicated in this repository.

## Analysis included
1. Dataset structure, sample records, data types and missing-value inspection.
2. Cleaning of missing-value markers, duplicate rows and incomplete target-price records.
3. Descriptive statistics for numerical and categorical variables.
4. IQR-based potential outlier assessment.
5. Eight visualisations:
   - Automobile price distribution (histogram)
   - Number of records by manufacturer (bar chart)
   - Fuel-type distribution (count plot)
   - Price by body style (box plot)
   - Engine size vs price (scatter plot)
   - Horsepower vs price (scatter plot)
   - Numerical-feature correlation heatmap
   - Average price by fuel type (bar chart)
6. Calculated findings, limitations and conclusion.
7. Automatic generation of a PDF report with the actual analysis results.

## Tools and libraries
Python, pandas, NumPy, Matplotlib, Seaborn, ucimlrepo, ReportLab, Jupyter.

## Run in Visual Studio Code
1. Install Python 3 and the VS Code **Python** and **Jupyter** extensions.
2. Clone this repository or download the notebook.
3. Open `Cars_EDA_Project.ipynb` in VS Code and select a Python kernel.
4. Run the first cell to install dependencies.
5. Select **Run All**.
6. The notebook creates a `cars_eda_outputs/` folder containing eight chart images and `Cars_EDA_Project_Report.pdf`.

Alternatively, install dependencies from the terminal:

```bash
python -m pip install -r requirements.txt
```

Then open the notebook in VS Code and run all cells.

## Project outputs
The generated PDF is the evidence-based report. It is created only after the notebook runs successfully. Review the figures and findings before submission; do not report unverified results.

## Limitations
The dataset is small and historical (1985), so it does not represent today's automobile market. Correlation is descriptive and does not establish causation.

## Academic note
This repository documents the analysis workflow. The student should review the notebook, understand the cleaning choices and be prepared to explain the results.
