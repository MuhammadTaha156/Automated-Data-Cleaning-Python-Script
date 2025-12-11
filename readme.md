
# 🧹 Automated Data Cleaning Python Script

This repository provides a streamlined and automated solution for performing essential data cleaning and standardization tasks on any tabular dataset (like a CSV file) using Python and the Pandas library.

The core script, found in `main.ipynb`, can be easily adapted to turn your raw, messy data into a clean, structured, and analysis-ready format.

## 🌟 What This Script Does

This script implements a series of standard data preparation techniques to ensure data quality and consistency:

| Cleaning Task | Description |
| :--- | :--- |
| **Column Name Standardization** | Converts all column headers to a clean, consistent format (e.g., `ORDER NUMBER` becomes `order_number`) by making them lowercase, stripping whitespace, and replacing spaces with underscores (snake_case). |
| **Whitespace & String Cleaning** | Removes leading and trailing whitespace from all text/categorical (object) columns. |
| **Missing Value Normalization** | Converts various string representations of "Not Applicable" or "Missing Data" (like "na", "None", "null", "") into the standard NumPy `NaN` value for uniform handling. |
| **Data Type Standardization (Dates)** | Identifies common date columns (e.g., containing "date," "time") and converts them from string objects to the proper Pandas `datetime` format. |
| **Feature Creation (Time Series)** | Extracts temporal components like Year, Month, and Day from the primary datetime column into new, separate integer columns for time-series analysis. |
| **Missing Data Imputation** | Fills in missing `NaN` values using a common strategy: **Numerical** columns are filled with the **Median**, and **Categorical** columns are filled using **Forward Fill (`ffill`)**. |

## 🚀 How to Use the Script for Your Own Data

You can easily automate the cleaning of your own CSV file by following these simple steps:

### 1. Prerequisites

Ensure you have Python and the necessary libraries installed:
```bash
pip install pandas numpy jupyter
````

### 2\. Set Up Your File

1.  Place your raw, uncleaned CSV data file into the same directory as the `main.ipynb` script.

2.  **Crucially:** Update the file path in the **second code cell** of the `main.ipynb` notebook to point to your file.

    ```python
    # Cell 2: Update the file loading line
    df = pd.read_csv("YOUR_FILE_NAME.csv", encoding="latin1") 
    ```

    *(Note: Use `encoding="latin1"` or `encoding="utf8"` based on your file's specific encoding, or remove the argument if your file is standard UTF-8.)*

### 3\. Run the Automation

Open the `main.ipynb` file in Jupyter or VS Code, and then execute all cells in the notebook sequentially.

### 4\. Output

The final cell in the notebook will save your newly cleaned dataset as **`Cleaned_File.csv`** in the same repository folder. Your data is now ready for exploratory analysis or model building\!

## 📘 Core Code Snippets (For Reference)

The magic of the automation happens in these key sections:

#### **Cleaning Column Names**

```python
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
```

#### **Imputing Missing Values**

```python
for col in df.columns:
    if pd.api.types.is_numeric_dtype(df[col]):
        # Fills numerical data with the column median
        df[col] = df[col].fillna(df[col].median())
    elif pd.api.types.is_datetime64_any_dtype(df[col]):
        # Skips datetime columns (can be enhanced if needed)
        pass 
    else:
        # Fills categorical data with the last known non-null value (Forward Fill)
        df[col] = df[col].fillna(df[col].ffill())
```
